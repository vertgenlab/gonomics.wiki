# Git Help

### Creating a Branch
Never work directly on `main` branch. Create a new branch to commit any changes. 

First get the latest version of the `main` branch
```shell
git checkout main
git pull
```
Create the branch locally
``` shell
git checkout -b [name-of-new-branch]
```
Push the branch to github
```shell
git push origin [name-of-new-branch]
```
### Merge main into your branch
Try to keep your brach upto date with the `main` branch to prevent merge conflicts. Here is one way to do this.

First update your local main branch
```shell
git checkout main
git pull
```
Go back to your branch
```shell
git checkout [feature-branch]
```
Merge the updated `main` branch into your branch
```shell
git merge main
```
<b>Resolve any merge conflicts before creating a PR or submitting your code for review.</b>