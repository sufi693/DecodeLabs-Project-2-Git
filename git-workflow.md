# Git Workflow Guide

## Daily Workflow

### Step 1: Pull latest changes
```bash
git pull origin main
```

### Step 2: Create a feature branch
```bash
git checkout -b feature/new-feature
```

### Step 3: Make changes and commit
```bash
git add .
git commit -m "feat: add new feature"
```

### Step 4: Push to remote
```bash
git push origin feature/new-feature
```

### Step 5: Create Pull Request on GitHub
- Go to GitHub → Pull Requests → New Pull Request
- Select your branch → Create PR
- Request review → Merge after approval

---

## Handling Merge Conflicts

```bash
# When a conflict occurs during merge:
git merge feature/login

# Git marks conflicts in files like:
# <<<<<<< HEAD
# (your changes)
# =======
# (incoming changes)
# >>>>>>> feature/login

# Fix the conflict manually, then:
git add .
git commit -m "fix: resolve merge conflict"
```

---

## Undoing Changes

| Scenario | Command |
|----------|---------|
| Unstage a file | `git reset HEAD <file>` |
| Discard local changes | `git checkout -- <file>` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |
| Undo last commit (discard changes) | `git reset --hard HEAD~1` |

---

## Best Practices
1. Commit often with meaningful messages
2. Never commit directly to `main`
3. Use `.gitignore` for sensitive/generated files
4. Pull before push to avoid conflicts
5. Write descriptive PR descriptions
