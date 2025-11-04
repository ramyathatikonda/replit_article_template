# GitHub Push Instructions

## How to Push this Code to GitHub

Follow these steps to push the code to the `articleFromTemplate` branch of your repository:

### 1. Remove Replit-specific files from git tracking

First, remove any Replit-specific files that may be tracked by git:

```bash
git rm --cached .replit 2>/dev/null || true
git rm --cached replit.nix 2>/dev/null || true
git rm --cached generated-icon.png 2>/dev/null || true
git rm --cached template.html 2>/dev/null || true
```

### 2. Add the GitHub remote

```bash
git remote add github https://github.com/ramyathatikonda/replit_article.git
```

If the remote already exists, you can update it:
```bash
git remote set-url github https://github.com/ramyathatikonda/replit_article.git
```

### 3. Create and switch to the articleFromTemplate branch

```bash
git checkout -b articleFromTemplate
```

### 4. Add all files to staging

```bash
git add .
```

### 5. Commit the changes

```bash
git commit -m "Add Vue.js Medscape article page from template"
```

### 6. Push to GitHub

```bash
git push -f github articleFromTemplate
```

Note: The `-f` flag forces the push, which will overwrite any existing content in the branch as requested.

### Verify

After pushing, visit: https://github.com/ramyathatikonda/replit_article/tree/articleFromTemplate

## Files Excluded from Git

The following Replit-specific files are excluded via .gitignore:
- .replit
- replit.nix
- generated-icon.png
- template.html

Only the clean Vue.js application code will be pushed to GitHub.
