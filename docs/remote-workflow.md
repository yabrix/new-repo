# Remote Workflow

A remote repository is a version of a project hosted on the internet or a network. Git lets you connect local work to a remote repository so you can share changes with others. The remote named `origin` usually points to the repository you cloned.

Use `git push` to send commits from your local branch to GitHub. Use `git pull` to bring changes from a remote branch into your current local branch. In team projects, contributors push their feature branches and open pull requests so teammates can review the changes before merging them into `main`.

## Example commands

Push this branch to GitHub and set it as the upstream branch:

```bash
git push -u origin feature/remote-workflow
```

Get changes from the remote `main` branch:

```bash
git pull origin main
```

## Sources

- [About remote repositories](https://docs.github.com/en/get-started/git-basics/about-remote-repositories)
- [Getting changes from a remote repository](https://docs.github.com/en/get-started/using-git/getting-changes-from-a-remote-repository)
- [Pushing commits to a remote repository](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository)
Check which remote repository `origin` points to:

```bash
git remote -v
```
