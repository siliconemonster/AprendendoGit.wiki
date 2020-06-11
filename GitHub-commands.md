## **GitHub**
### **git clone [URL]:**
clones the repository from the github to your computer (it creates a directory)
### **git push:**
push the changes we've made after commiting to the remote repository on github
### **git config --global credential.helper.cache:**
configures helper so we don't have to type the password every time we interact with the remote repository (lasts for 15 minutes)
### **git pull:**
pulls updates from remote repository (merges, unlike fetch)
### **git remote -v:**
shows the URLs associated with the origin remote
### **git remote show origin:**
get more information about the remote
### **git branch -r:**
lists remote branches
### **git fetch:**
sync the data (doesn't merge, unlike pull)
### **git log origin/master:**
shows the log of both local and remote repositories
### **git merge origin/master:**
merges locally local and remote repositories
### **git checkout [new branch name]:**
if a new branch was created on the remote repository, and you've pulled it locally, adds this new branch to your local repository
### **git remote update:**
get the contents of remote branches without automatically merging any contents into the local branches
### **git push -u origin new_branch_name:**
to push a branch for the first time to a remote repository
### **git rebase branch_name:**
change the base of the current branch to be branch_name (recommits things and changes linear order) so you can fastforward merge
### **git push --delete origin branch_name:**
remove the remote branch
### **git rebase --continue:**
continue rebase after solving conflicts

## **Collaborations on GitHub**
### **git rebase -i branch_name:**
interactive version of rebase command (edit commit message, combine commits)
### **git push -f:**
force push