# 📘 Git Commands Reference

A simple guide to commonly used Git commands with examples.

---

## 🔍 Check Repository Status

```bash
git status
```

Shows the current state of the working directory and staging area.

---

## ➕ Add Files to Staging

```bash
git add *
```

Adds all files to the staging area.

```bash
git add .
```

Adds all changes (recommended over `*`).

---

## ❌ Remove Files from Staging

```bash
git rm --cached *
```

Removes files from staging area (keeps them in working directory).

---

## 💾 Commit Changes

```bash
git commit -m "Committing first file"
```

```bash
git commit -m "I am committing in dev branch"
```

Saves staged changes with a message.

---

## ⚙️ Git Configuration

```bash
git config --global --edit
```

Opens global Git configuration file.

---

## 📜 View Commit History

```bash
git log
```

Detailed commit history.

```bash
git log --oneline
```

Compact one-line history.

---

## 🌿 Branch Management

### Create a New Branch

```bash
git checkout -b dev
```

### List Branches

```bash
git branch
```

### Switch Branch

```bash
git checkout master
git checkout dev
```

---

## 📂 File Operations (Shell Commands)

```bash
ls -lrth
```

List files with details.

```bash
vi hello-doston.txt
```

Edit file using `vi`.

---

## 📁 Navigate Directories

```bash
cd git-for-devops/
```

---

## 📜 View Command History

```bash
history
```

---

# 🧠 Notes

* Always run `git status` before committing.
* Use meaningful commit messages.
* Prefer `git add .` over `git add *`.
* Use branches (`dev`, `master`) for better workflow.

---

# 🚀 Quick Workflow Example

```bash
git status
git add .
git commit -m "Added new feature"
git checkout -b dev
git checkout dev
git log --oneline
```
