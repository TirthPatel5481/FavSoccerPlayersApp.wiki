Version Control: Why Git?

1 What is Source Control?
Source control (also known as version control) is a system that tracks changes in a project’s files and code over time. It allows multiple developers to work together efficiently while maintaining a history of all changes.

2 What Type of Source Control Am I Using?
For this project, I am using **Git**, which is a **distributed version control system (DVCS)**.

3 Why Did I Choose Git Over Other Version Control Tools?
There are several version control systems available, including **SVN (Subversion), Mercurial, and Perforce**. However, Git is the most popular and widely used system because of the following reasons:

Git is Distributed (Unlike SVN)
Unlike centralized systems like SVN, Git allows every developer to have a complete local copy of the project.
This means developers can work offline and push changes when ready.

Git Has Powerful Branching & Merging
- Git allows developers to create branches for different features or bug fixes.
- These branches can be **merged back into the main project without affecting other work.
- This makes collaboration easier and prevents conflicts.

Git Provides Strong Collaboration & Backup (With GitHub)
- Git integrates seamlessly with GitHub, making it easy for teams to collaborate, track changes, and manage projects.
- Every change is logged in commit history, allowing developers to revert back if needed.
- GitHub also provides additional tools like **issue tracking, pull requests, and CI/CD integrations**.

Basic Git Commands
Here are some essential Git commands used in this project:
git status
git commit -m "Your message"
git push origin main


