# Project 2: Version Control with Git

## Overview
This project demonstrates proficiency in Git version control and GitHub collaboration — the foundation of every DevOps workflow.

## Goal
Manage project code using Git and GitHub, understand branching, commits, and collaborative workflows.

## Key Concepts Demonstrated

### 1. Repository Initialization
```bash
git init
git remote add origin <repo-url>
```

### 2. Basic Git Workflow
```
Working Directory → Staging Area → Local Repository → Remote Repository
      |                |                |                  |
   git add          git commit       git push           GitHub
```

### 3. Branching Strategy
```
main ──────────────────────────────────────────── (stable/production)
  │
  ├── feature/login ──── commit ──── commit ──┐
  │                                           │ (merge)
  ├───────────────────────────────────────────┘
  │
  ├── feature/dashboard ──── commit ──────────┐
  │                                           │ (merge)
  └───────────────────────────────────────────┘
```

### 4. Commit History
Each commit represents a meaningful change with a descriptive message:
- `feat: add user login page`
- `fix: resolve database connection issue`
- `docs: update README with setup instructions`

## Git Commands Reference

| Command | Purpose |
|---------|---------|
| `git init` | Initialize a new repository |
| `git clone <url>` | Clone a remote repository |
| `git status` | Check working directory status |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Commit staged changes |
| `git push origin main` | Push to remote |
| `git pull origin main` | Pull latest changes |
| `git branch <name>` | Create a new branch |
| `git checkout <name>` | Switch to a branch |
| `git merge <branch>` | Merge branch into current |
| `git log --oneline` | View commit history |
| `git diff` | View unstaged changes |
| `git stash` | Temporarily save changes |

## Project Structure
```
Project-2-Git/
├── README.md              # Project documentation
├── git-workflow.md        # Detailed Git workflow guide
├── src/
│   └── app.py            # Sample application
├── .gitignore             # Git ignore rules
└── CHANGELOG.md           # Version history
```

## Branching Demo
This project uses branches to demonstrate feature development:
- `main` — stable production code
- `feature/*` — new features developed in isolation
- Merges done via Pull Requests for code review

## Key Learnings
- Git tracks every change with full history
- Branches allow parallel development without conflicts
- Commits should be atomic and descriptive
- `.gitignore` prevents unnecessary files from being tracked
- Pull Requests enable team code review before merging

---
*DecodeLabs Internship | Batch 2026*
