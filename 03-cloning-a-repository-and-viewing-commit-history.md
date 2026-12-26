# **Cloning a Repository and Viewing Commit History**

DETAILED NOTES • GIT & GITHUB • UNDERGRADUATE LEVEL

## **UNIT 1: CLONING A REPOSITORY**

### **1. Introduction to Repository Cloning**

Repository cloning is the process of creating a local copy of an existing Git repository on a computer.

It allows developers to download a project from a remote platform such as GitHub, GitLab or Bitbucket and work on it using their local development environment.

When a repository is cloned, it includes:

- All project files and folders.
- Complete commit history.
- Branch information.
- Repository configuration.
- Connection information about the original remote repository.

**Example:** If a developer finds a project on GitHub, they can clone it to their computer and make changes without directly modifying the original online repository.

### **2. What is a Git Repository?**

A Git repository is a storage location where a project's files, folders and complete history of changes are maintained.

It helps developers track modifications, manage different versions and collaborate with other developers.

There are two main types of repositories:

**1. Local Repository**

A local repository is stored on the developer's computer. It allows developers to create files, modify existing files, save changes and manage project versions.

**2. Remote Repository**

A remote repository is hosted on an online platform such as GitHub or GitLab. It allows multiple developers to access and collaborate on the same project.

### **3. Purpose of Cloning a Repository**

The main purposes of repository cloning are:

1. **Working locally:** Developers can work on projects directly from their computers.
2. **Collaboration:** Multiple developers can work on the same project.
3. **Access to project history:** Cloning provides access to previous commits and changes.
4. **Backup:** Developers can maintain a local copy of an online project.
5. **Learning and practice:** Students can download existing projects to understand their structure and functionality.
6. **Development:** Developers can modify, test and improve projects locally.

1. Git Log
Meaning: git log is a Git command used to display the complete commit history of a repository.

It provides information about all recorded commits, starting with the most recent commit.

Information displayed:
- Commit ID (unique hash).
- Author name and email.
- Date and time of the commit.
- Commit message.
- Previous commit reference (parent commit).
Purpose:
1. To track changes made to a project.
2. To identify who made a particular change.
3. To understand the development history.
4. To examine previous commits.



2. Git Log -n 5
Meaning: This command displays only the five most recent commits from the repository.

Here:
- git log displays commit history.
- -n specifies the number of commits to display.
- 5 represents the number of commits.
Purpose:
1. To view recent project changes.
2. To avoid displaying lengthy commit histories.
3. To quickly check the latest development activities.
4. To identify recent commits.
Important: You can replace 5 with any other number depending on how many commits you want to view.


3. Git Log --Stat
Meaning: git log --stat is used to display commit history along with statistics about the files changed in each commit.

It provides information about how many files were modified and how many lines were added or deleted.

Information displayed:
- Commit ID.
- Author details.
- Commit date.
- Commit message.
- Names of modified files.
- Number of insertions (added lines).
- Number of deletions (removed lines).
Purpose:
1. To understand the impact of each commit.
2. To identify which files were modified.
3. To check how many lines were added or deleted.
4. To analyze project development.

4. Git Log --oneline
1. Meaning
git log --oneline is a Git command used to display commit history in a short and compact format.

Instead of displaying complete details about every commit, it shows each commit in a single line.
2. Information Displayed
It displays two main things:
1. Short Commit ID: A shortened version of the unique commit hash.
2. Commit Message: A short description of the changes made in that commit.
3. Purpose
- To view commit history quickly.
- To save terminal space.
- To identify recent commits easily.
- To understand project development.
- To find a particular commit quickly.

![alt text](<Screenshot 2026-12-26 at 11.59.13 PM.png>)
![alt text](<Screenshot 2026-12-26 at 11.56.27 PM-1.png>)
![alt text](<Screenshot 2026-12-26 at 11.57.48 PM.png>)