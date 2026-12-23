# Basic Git Commands

1. Introduction

Git is a free and open-source version control system used to track changes in files and manage software development projects. It allows developers to save different versions of their work, collaborate with others, and return to previous versions when necessary. Git commands are used through a terminal or command-line interface to create repositories, manage files, record changes, and share projects with platforms such as GitHub.

2. Basic Git Commands 

 1. `git --version:Checks the installed version of Git.
 2. `git config`:Configures the user's name and email address for Git commits.
 3. `git init`:Creates a new Git repository in the current directory.
 4. `git clone`:Copies an existing repository to your local computer.
 5. `git status`:Shows the current state of the working directory, including modified and untracked files.
 6. `git add`:Stages files so their changes can be included in the next commit.
 7. `git commit`:Records staged changes in the local repository with a descriptive message.
 8. `git log`:Displays the history of commits in the repository.
 9. `git diff`:Shows changes that have not yet been staged.
 10. `git branch`:Lists existing branches in the repository.
 11. `git switch`:Switches to another branch or creates and switches to a new branch.
 12. `git merge`:Combines changes from another branch into the current branch.
 13. `git pull`:Downloads and integrates changes from a remote repository into the current branch. 
 14. `git push`:Uploads local commits to a remote repository.
 15. `git remote -v`:Displays the remote repositories connected to the local repository.

The following commands demonstrate how to create a repository, track a file, save changes, and upload them to GitHub.

  git init
  git add .
  git commit -m "Initial commit"
  git remote add origin https://github.com/username/project.git
  git push -u origin main


  In the above example:-
- git init: creates a local repository.
- git add .: stages the project files.
- git commit: records the staged changes.
- git remote add origin: connects the local repository to a GitHub repository.
- git push -u origin main: uploads the commits to the remote `main` branch and sets its upstream tracking relationship.
 -git log --oneline: displays previous commits and helps developers track project changes.

 4. Conclusion

Git is an essential tool for version control and software development. Commands such as `git init`, `git add`, `git commit`, `git status`, `git pull`, and `git push` help users manage files, track changes, and collaborate effectively. Understanding these basic commands provides a strong foundation for using Git and GitHub in academic and professional projects.

# Best Practices when using Git
  - Write clear and meaningful commit messages.
  - Check the project status before committing changes.
  - Commit changes regularly to save your progress.
  - Use branches to work on different features.
  - Pull the latest changes before starting new work.

##Contributor Information
  - Name:Yeabsira Esayas
  - Student ID: Ets 1724/18
