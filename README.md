Git Push Tutorial on Arch Linux

This repository demonstrates a complete and correct workflow for pushing a local project from Arch Linux to GitHub using Git.

Requirements

Arch Linux

Git installed

A GitHub account

Install Git if needed:

sudo pacman -S git


Check Git:

git --version

1. Configure Git Identity (One Time Only)

Git needs to know who creates the commits.

git config --global user.name "YOUR_GITHUB_USERNAME"
git config --global user.email "YOUR_GITHUB_EMAIL"


Verify:

git config --global --list

2. Create Repository on GitHub (Short)

Create a new repository on GitHub

Copy the repository HTTPS link

Example:

https://github.com/USERNAME/git-try.git

3. Prepare Project Directory
cd ~/Documents
mkdir code
cd code


Create a sample file:

touch main.py
nano main.py


Example content:

print("Hello from Arch Linux")

4. Initialize Git Repository
git init


This command turns the directory into a Git repository.

5. Use main Branch

GitHub uses main as the default branch.

git branch -m main

6. Add Files to Staging Area
git add .


Check status:

git status

7. Commit Changes
git commit -m "initial commit"


A commit is a snapshot of your project at a specific point in time.

8. Connect Local Repo to GitHub
git remote add origin https://github.com/USERNAME/git-try.git


Verify:

git remote -v

9. Push to GitHub (First Time)
git push -u origin main


Login when prompted:

Username: GitHub username

Password: GitHub Personal Access Token (PAT)

GitHub no longer supports account passwords for Git operations.

10. Daily Workflow

After making changes:

git status
git add .
git commit -m "your commit message"
git push

Notes

Use Personal Access Token or SSH for authentication

-u is only required on the first push

Recommended for Arch Linux users to use SSH for long-term projects

Result

After a successful push:

Local branch main is synced with origin/main

Files appear on GitHub repository
