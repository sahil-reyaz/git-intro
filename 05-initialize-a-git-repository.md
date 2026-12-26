Initializing a Git Repository – Detailed Notes
GIT & GITHUB • THEORY NOTES • WITHOUT CODE
1. Introduction
Initializing a Git repository is the process of creating a new Git repository in a project folder.

It is the first step when starting a new project that needs version control.

When a repository is initialized, Git creates a hidden directory named .git inside the project folder. This directory stores important information required for tracking changes, maintaining commit history and managing different versions of the project.

Example: Suppose you are creating a new website. Before making changes to its files, you can initialize a Git repository to track the entire development process.
2. What is a Git Repository?
A Git repository is a storage system that maintains project files and records their changes over time.

It allows developers to:
- Track modifications in project files.
- Maintain different versions of a project.
- View previous changes.
- Collaborate with other developers.
- Restore earlier versions when required.
3. Purpose of Initializing a Git Repository
The main purposes are:
1. Version Control: Helps maintain different versions of project files.
2. Change Tracking: Records modifications made to files.
3. Project Management: Keeps project development organized.
4. Commit History: Maintains a history of saved changes.
5. Collaboration: Makes it easier to share and manage projects with other developers.
6. Backup and Recovery: Helps recover previous versions of files.
4. What Happens When a Git Repository Is Initialized?
When a new Git repository is initialized:
- Git creates a hidden .git directory.
- The project folder becomes a Git-managed repository.
- Git prepares the repository to track changes.
- Git establishes the internal structure needed for commits and branches.
- The repository is ready for adding files and recording changes.
Important: Initializing a repository does not automatically upload files to GitHub. It creates a local Git repository on your computer.
5. Components of a Git Repository
A Git repository contains several important internal components.
Component	Description
Working Directory	Contains the actual project files.
Staging Area	Holds changes selected for the next commit.
Repository Database	Stores committed project snapshots and related objects.
Configuration	Stores repository-specific settings.
Branch Information	Maintains information about development branches.
1. Git Init (Initialize Repository)
Meaning:

Git Init is a command used to initialize or create a new Git repository inside an existing project folder.

It is generally the first step when starting version control for a new project.

What happens during initialization?
- Git creates a hidden directory named .git.
- The project folder becomes a Git repository.
- Git prepares the folder for tracking changes.
- The repository becomes ready for staging and committing files.
Purpose of Git Init:
1. To start version control.
2. To track project modifications.
3. To maintain project history.
4. To manage different versions of files.
5. To prepare a project for GitHub integration.
2. Git Status
Meaning:

Git Status is a command used to check the current state of a Git repository.

It tells developers which files have been modified, which files are new, which changes are staged and which changes are not yet committed.

Information provided by Git Status:
1. Current branch name.
2. Modified files.
3. Untracked files.
4. Staged files.
5. Changes ready for the next commit.
6. Whether the working directory is clean.
3. Git Add
Meaning:

Git Add is a command used to move new or modified files into the staging area.

The staging area is an intermediate location where developers prepare changes before saving them permanently as a commit.

Purpose of Git Add:
1. To select files for the next commit.
2. To prepare modified files for saving.
3. To organize changes before committing.
4. To control which modifications become part of a commit.
How it works:
1. A developer creates or modifies a file.
2. Git recognizes the changes.
3. The developer selects the required files.
4. Git places those changes in the staging area.
5. The selected changes become ready for committing
![alt text](<Screenshot 2026-12-27 at 12.48.56 AM.png>)