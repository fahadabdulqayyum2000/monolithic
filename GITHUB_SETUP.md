# GitHub Setup Guide

This guide will help you push your monorepo to GitHub as a single repository.

## Step 1: Initialize Git Repository

If you haven't already initialized git, run:

```bash
git init
```

## Step 2: Add All Files

Add all files to git:

```bash
git add .
```

## Step 3: Create Initial Commit

```bash
git commit -m "Initial commit: Monorepo setup with frontend, backend, and infrastructure"
```

## Step 4: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., "my-monorepo-project")
5. **Do NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

## Step 5: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use the commands for "push an existing repository":

```bash
# Replace <your-username> and <your-repo-name> with your actual values
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git branch -M main
git push -u origin main
```

Or if you prefer SSH:

```bash
git remote add origin git@github.com:<your-username>/<your-repo-name>.git
git branch -M main
git push -u origin main
```

## Step 6: Verify

Visit your GitHub repository URL to verify all files are pushed correctly.

## Future Updates

For future changes:

```bash
git add .
git commit -m "Your commit message"
git push
```

## Monorepo Benefits

- **Single Repository**: All code in one place
- **Shared Dependencies**: Easy to manage shared packages
- **Atomic Commits**: Changes across multiple apps in one commit
- **Simplified CI/CD**: One pipeline for all services
- **Better Collaboration**: Team can see all changes in one place

