---
name: precise-rebase
description: 精确控制的 rebase master 流程。当用户需要精确控制冲突处理策略、区分分支修改文件和非分支修改文件、rebase 完成后需要确认再推送时使用。触发词：同步master、同步远端master、rebase master、rebase到master、rebase主干、同步主干、精确rebase、手动解决冲突、rebase并展示diff、控制冲突处理、拉取master并rebase、分支文件冲突手动解决。
---

# Precise Rebase Skill

精确控制的 rebase master 流程，适用于需要对冲突处理策略有细粒度控制的场景。

---

## 🎯 核心诉求

本 skill 严格遵循以下原则：

| 规则 | 说明 |
|------|------|
| **1. 分支文件保留** | 当前分支修改的文件（如 15 个文件）改动必须保留 |
| **2. 其他文件同步 master** | 非当前分支修改的所有文件，以 master 最新版本为准 |
| **3. 分支文件冲突 → 手动解决** | 如果当前分支修改的文件存在冲突，**必须停下来强制手动解决**，不允许自动 resolve |
| **4. 非分支文件冲突 → master 版本** | 如果冲突文件不在当前分支修改范围内，直接采用 master 版本（`git checkout --ours`） |

---

## 触发场景

当用户说以下关键词时触发：
- "同步 master"、"同步远端 master"、"rebase master"、"rebase 到 master"
- "rebase 主干"、"同步主干"、"精确 rebase"、"手动解决冲突"
- "rebase 并展示 diff"、"控制冲突处理"、"拉取 master 并 rebase"
- "分支文件冲突必须手动解决"、"非分支文件以 master 为主"
- "拉取最新 master"、"当前分支文件冲突手动解决"

---

## 执行流程

### Step 1: 拉取最新远端 master

```bash
cd <项目根目录>
GIT_LFS_SKIP_SMUDGE=1 git fetch origin master
```

> **注意**：使用 `GIT_LFS_SKIP_SMUDGE=1` 跳过 LFS 下载，避免认证错误。

---

### Step 2: 列出当前分支修改的文件清单

```bash
# 列出当前分支相对于 master 的所有修改文件
git diff --name-only origin/master...HEAD
```

**记录这些文件**，后续冲突处理时会用到。

---

### Step 3: 记录当前 HEAD 作为回退保障

```bash
CURRENT_HEAD=$(git rev-parse HEAD)
echo "回退点: $CURRENT_HEAD"
```

如果 rebase 过程出问题，可以 `git reset --hard $CURRENT_HEAD` 回退。

---

### Step 3.5: 预检测可能冲突（可选但推荐）

```bash
# 潜在冲突 = 「分支自 merge-base 起改过的文件」∩「master 自 merge-base 起改过的文件」
MERGE_BASE=$(git merge-base HEAD origin/master)

echo "分支修改文件数量: $(git diff --name-only "$MERGE_BASE" HEAD | wc -l)"

comm -12 <(git diff --name-only "$MERGE_BASE" HEAD | sort) \
         <(git diff --name-only "$MERGE_BASE" origin/master | sort)
```

> 输出即两侧都动过的文件，这些才可能需要手动处理冲突。
>
> 不要用「对每个分支文件跑一次 `git diff | grep`」的写法判定：任何有改动的文件都会命中，结果会把全部分支文件都报成冲突，预检失去意义。

---

### Step 4: 执行 rebase

```bash
GIT_LFS_SKIP_SMUDGE=1 git rebase origin/master
```

---

### Step 5: 冲突处理策略（关键！）

#### rebase 中 ours/theirs 语义说明

**重要**：rebase 时 `ours`/`theirs` 语义与 merge 相反！

| 操作 | ours | theirs |
|------|------|--------|
| **merge** | 当前分支 | 合入的分支 |
| **rebase** | rebase onto 的目标（master） | 当前分支的 commit |

因此：
- `git checkout --ours <file>` → 接受 **master** 版本
- `git checkout --theirs <file>` → 接受 **当前分支** 版本

#### 冲突处理规则（对应核心诉求）

| 冲突文件类型 | 处理策略 | 命令 |
|--------------|----------|------|
| **非分支修改文件** | 自动采用 master 版本 | `git checkout --ours <file> && git add <file>` |
| **分支修改文件** | **强制暂停，禁止自动 resolve** | 告知用户，等待手动解决 |

```bash
# 非分支修改文件冲突 → 自动接受 master 版本
git checkout --ours <file>  # 接受 master 版本
git add <file>

# 分支修改文件冲突 → 必须暂停，让用户手动解决
# - 告知用户冲突文件路径
# - 提供冲突内容预览
# - 等待用户解决后再继续
# - 禁止自动 resolve！
```

#### 冲突处理脚本

```bash
# 获取冲突文件列表
CONFLICT_FILES=$(git diff --name-only --diff-filter=U)

# 分支修改文件清单（Step 2 记录的，每行一个文件完整路径）
BRANCH_FILES="file1.tsx
file2.ts
..."

for FILE in $CONFLICT_FILES; do
  # 使用 -Fx 精确匹配完整路径（避免部分匹配问题）
  if echo "$BRANCH_FILES" | grep -Fxq "$FILE"; then
    # 分支修改文件 → 暂停让用户手动解决
    echo "⚠️ 冲突文件 [$FILE] 是分支修改文件，需要手动解决"
    echo "解决后执行: git add $FILE && git rebase --continue"
    # 暂停等待用户
    exit 1  # 或 return，等待用户手动处理
  else
    # 非分支修改文件 → 接受 master 版本
    git checkout --ours "$FILE"
    git add "$FILE"
    echo "✅ [$FILE] 已接受 master 版本"
  fi
done
```

#### 自动化循环处理（推荐）

```bash
# 自动循环处理冲突直到完成或遇到分支文件冲突
auto_resolve_conflicts() {
  local BRANCH_FILES="$1"
  
  while true; do
    # 检查是否还在 rebase 中
    if [ ! -d .git/rebase-merge ]; then
      echo "✅ Rebase 完成"
      break
    fi
    
    # 获取当前进度
    local CURRENT=$(cat .git/rebase-merge/msgnum 2>/dev/null || echo "?")
    local TOTAL=$(cat .git/rebase-merge/end 2>/dev/null || echo "?")
    echo "📍 进度: $CURRENT/$TOTAL"
    
    # 获取冲突文件
    local CONFLICT_FILES=$(git diff --name-only --diff-filter=U)
    
    if [ -z "$CONFLICT_FILES" ]; then
      # 无冲突，继续下一个 commit
      GIT_LFS_SKIP_SMUDGE=1 git rebase --continue
      continue
    fi
    
    # 处理冲突
    local NEED_MANUAL=false
    for FILE in $CONFLICT_FILES; do
      if echo "$BRANCH_FILES" | grep -Fxq "$FILE"; then
        echo "⚠️ [$FILE] 是分支修改文件，需要手动解决"
        NEED_MANUAL=true
      else
        git checkout --ours "$FILE"
        git add "$FILE"
        echo "✅ [$FILE] 已接受 master 版本"
      fi
    done
    
    if [ "$NEED_MANUAL" = true ]; then
      echo "⏸️ 有分支文件冲突，等待手动解决"
      echo "解决后执行: git add <files> && git rebase --continue"
      return 1
    fi
  done
}

# 使用示例
BRANCH_FILES=$(git diff --name-only origin/master...HEAD)
auto_resolve_conflicts "$BRANCH_FILES"
```

---

### Step 6: 继续或完成 rebase

```bash
# 继续下一个 commit
GIT_LFS_SKIP_SMUDGE=1 git rebase --continue

# 如果所有冲突已解决，rebase 会自动完成
# 如果还有冲突，重复 Step 5
```

---

### Step 7: 展示 diff 让用户确认

```bash
# 展示文件变更概览
git --no-pager diff origin/master...HEAD --stat

# 展示 commit 列表
git --no-pager log origin/master..HEAD --oneline
```

**必须让用户确认 diff 无误后，再询问是否推送。**

---

### Step 8: 用户确认后推送

```bash
# 用户确认后再执行
git push --force-with-lease
```

> 使用 `--force-with-lease` 而非 `--force`，避免覆盖他人的提交。

---

## 常见问题

### Q1: rebase 过程中想放弃怎么办？

```bash
git rebase --abort
# 如果 abort 失败，清理残留状态
rm -rf .git/rebase-merge
git reset --hard $CURRENT_HEAD  # 回到 Step 3 记录的点
```

### Q2: 如何判断哪些文件是分支修改的？

```bash
# 方法 1: 相对于 master 的差异
git diff --name-only origin/master...HEAD

# 方法 2: 查看某个 commit 修改了哪些文件
git show --name-only <commit-hash>
```

### Q3: rebase 后发现有问题，如何回退？

```bash
# 查看 reflog 找到 rebase 前的 HEAD
git reflog

# 回退到指定点
git reset --hard <commit-hash>

# 同步远端
git push --force-with-lease
```

---

## 完整示例

```bash
# 1. 拉取最新 master
GIT_LFS_SKIP_SMUDGE=1 git fetch origin master

# 2. 记录分支修改文件
BRANCH_FILES=$(git diff --name-only origin/master...HEAD)
CURRENT_HEAD=$(git rev-parse HEAD)

# 3. 执行 rebase
GIT_LFS_SKIP_SMUDGE=1 git rebase origin/master

# 4. 如果有冲突，按规则处理
# - 非分支文件: git checkout --ours <file> && git add <file>
# - 分支文件: 暂停让用户手动解决

# 5. 继续 rebase
GIT_LFS_SKIP_SMUDGE=1 git rebase --continue

# 6. 展示 diff
git --no-pager diff origin/master...HEAD --stat
git --no-pager log origin/master..HEAD --oneline

# 7. 用户确认后推送
git push --force-with-lease
```

---

## 与 auto-rebase skill 的区别

| 特性 | auto-rebase | precise-rebase |
|------|-------------|----------------|
| 执行方式 | 后台批量自动 | 交互式单分支 |
| 冲突处理 | 自动跳过 | 精确控制 |
| 用户确认 | 无需确认 | 必须确认 diff |
| 适用场景 | 日常同步多个分支 | 需要精确控制的单分支 rebase |

---

## 注意事项

1. **LFS 跳过**：始终使用 `GIT_LFS_SKIP_SMUDGE=1` 避免 LFS 认证错误
2. **ours/theirs 反转**：rebase 中 `--ours` 是 master，`--theirs` 是当前分支
3. **安全推送**：使用 `--force-with-lease` 而非 `--force`
4. **回退保障**：开始前记录当前 HEAD，出错可回退
5. **用户确认**：rebase 完成后必须展示 diff 让用户确认再推送
