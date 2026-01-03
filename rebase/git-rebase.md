# 📝 Git Rebase

## 🔹 Meaning of Git Rebase
`git rebase` is a Git command used to move or replay commits of one branch onto another branch, creating a clean and linear commit history.

**In simple words:**  
👉 Rebase = rewrite history by placing your commits on top of another branch.

---

## 🔹 Purpose of Rebase
- Keep commit history clean and linear
- Update a feature branch with latest changes from `main`
- Avoid unnecessary merge commits
- Make code reviews easier

---

## 🔹 How Rebase Works
1. Git temporarily removes commits from the current branch  
2. Updates the branch to the latest commit of the base branch  
3. Re-applies (replays) the removed commits one by one  

---

## 🔹 Basic Syntax
```bash
git rebase <base-branch>
````

**Example:**

```bash
git rebase main
```

---

## 🔹 Common Rebase Workflow

```bash
git checkout main
git pull origin main
git checkout feature-branch
git rebase main
```

**After rebase:**

```bash
git push --force-with-lease
```

---

## 🔹 Rebase vs Merge

| Rebase                   | Merge                   |
| ------------------------ | ----------------------- |
| Rewrites history         | Preserves history       |
| Linear commit history    | Extra merge commit      |
| Cleaner PRs              | Shows branch structure  |
| Used on feature branches | Used on shared branches |

---

## 🔹 Handling Conflicts During Rebase

If a conflict occurs:

1. Git pauses the rebase
2. Fix conflicts manually
3. Stage resolved files
4. Continue rebase

```bash
git add <file>
git rebase --continue
```

**To cancel rebase:**

```bash
git rebase --abort
```

---

## 🔹 Best Practices

* Rebase only feature branches
* Never rebase shared or public branches
* Commit or stash changes before rebasing
* Use `--force-with-lease`, not `--force`
* Rebase before opening a Pull Request

---

## 🔹 Advantages of Rebase

* Clean and readable history
* No unnecessary merge commits
* Easier debugging with `git bisect`
* Professional workflow

---

## 🔹 Disadvantages of Rebase

* Rewrites commit history
* Dangerous on shared branches
* Requires force push

---

## 🔹 One-Line Definition (Exam Friendly)

**Git rebase is a process of moving or replaying commits from one branch onto another to maintain a linear project history.**

---

## 📝 Short Notes: Git Rebase Workflow

### 1️⃣ `git checkout main`

* Switches to the main branch
* Ensures you are working on the latest base branch

### 2️⃣ `git pull origin main`

* Fetches and merges latest changes from remote main
* Keeps local `main` up to date

### 3️⃣ `git checkout feature-branch`

* Switches to feature branch
* This is the branch to be rebased

### 4️⃣ `git rebase main`

* Replays feature commits on top of updated `main`
* Creates a clean, linear history
* May stop if conflicts occur

### 5️⃣ `git push --force-with-lease`

* Updates remote feature branch after history rewrite
* Safer than `--force`
* Prevents overwriting others’ work

---

## 🔑 One-Line Summary

This workflow updates a feature branch with the latest `main` branch changes using rebase while keeping commit history clean and professional.

```
