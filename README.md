<img width="1920" height="1080" alt="Screenshot 2026-06-24 153704" src="https://github.com/user-attachments/assets/b3e66ee2-abe6-49df-9f99-d5d782278b4a" />


Repository Setup and Contribution Guide

#Branching Strategy

We use the following branch structure:

main – Stable production-ready code
feature – New features
bugfix – Bug fixes

Example:

bash
git checkout main
git checkout -b feature/login-page

Changes should be made in feature or bugfix branches and merged into main through a Pull Request.

Pull Request Process

Before creating a Pull Request:

1. Pull the latest code from main.
2. Create a feature branch.
3. Make changes.
4. Run tests.
5. Commit and push your changes.
6. Open a Pull Request.

Every Pull Request should include:

Summary of changes
Testing performed
Related issue (if applicable)

 Main Branch Protection

The main branch is protected:

 Direct pushes are not allowed.
 Changes must go through a Pull Request.
 At least one review approval is required before merging.


.gitignore

The repository ignores generated and temporary files such as:

text
target
env 

This helps keep the repository clean and prevents sensitive files from being committed.


#Contribution Workflow

bash
Get latest changes
git checkout main
git pull origin main

 Create a branch
git checkout -b feature/my-feature

 Make changes and test

 Commit changes
git add .
git commit -m "feat: add new feature"

 Push branch
git push origin feature/my-feature


Then create a Pull Request and wait for review before merging.
