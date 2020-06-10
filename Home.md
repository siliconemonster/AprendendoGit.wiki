# **The git commands:**

## **First Steps with Git**
### **git init:** 
initializes a git repository
### **git config --global user.name "[name]":** 
Sets the name you want attached to your commit transactions
### **git config --global user.email "[email address]":** 
Sets the email you want attached to your commit transactions
### **git add file_name:** 
adds a file to the staging area
### **git commit:** 
commits a file to the repository
### **git commit -m 'comment':** 
commits a file to the repository along with comments
### **git log:** 
shows history log of commits
### **git status:** 
shows the status of a file, if there's any change made ready for adding or commiting
### **git config -l:** 
shows our configurations (user, email, etc)

## **Advances Git Interactions**
### **git commit -a -m 'comment':** 
if the file already existed and was modified, you can "skip" the staging step. It does both adding and commiting
### **git log -p:** 
produces patch text
### **git show object_id:** 
shows various objects
### **git diff:** 
shows edited parts of the file if not staged yet
### **git diff --staged:** 
shows edited parts of a staged file
### **git add -p:** 
shows patched parts of the file and adds to staged area
### **git mv old_file_name new_file_name:** 
renames or moves a file
### **git rm file_name:** 
deletes a file
### **echo file_name > gitignore:** 
creates a file and writes in it which other files are going to be ignored by the repository
### **git add (star) :**
ads every file to the staging area

## **Undoing Things**
### **git checkout file_name:**
before staging, changes a file back to its earlier commit state
We use it to check out the latest snapshot for both files and for branches
### **git checkout -p file_name:**
before staging, returns individual changes back to its earlier commit state
### **git reset:** 
unstages changes
### **git commit --amend:**
overwrites the previous commit. BE CAREFUL: IT OVERWRITES THE LAST COMMIT, WHETHER IT HAS BEEN MADE BY YOU OR ANYONE ELSE
### **git revert:** 
reverts the change in the latest commit, but the log is not erased, it tells something has been reverted
### **git revert [commit id chain]:** 
reverts the change in the specific commit, but the log is not erased, it tells something has been reverted

## **Branching and Merging**
### **git branch:** 
shows the list of all the branches in our repository
### **git branch [name of new branch]:** 
creates a new branch
### **git checkout [name of branch]:** 
switches to other branch
We use it to check out the latest snapshot for both files and for branches
### **git checkout -b [name of new branch]:** 
creates a new branch and switches to it (shortcut)
### **git branch -d [name of branch to be deleted]:**
deletes a branch
### **git branch -D [name of branch to be deleted]:**
FORCIBLY deletes a branch 
### **git merge [branch name]:** 
merges the differences from one branch into the current branch
### **git log --graph --oneline:**
seeing the commits as a graph with only one line per commit
### **git merge --abort:** 
stops the merge and resets the files in the working tree back to the previous commit before the merge ever happened

## **GitHub**
### **git clone [address]:** 
clones the repository from the github to your computer (it creates a directory)
### **git push:** 
push the changes we've made after commiting to the remote repository on github
### **git config --global credential.helper.cache:** 
configures helper so we don't have to type the password every time we interact with the remote repository (lasts for 15 minutes)
### **git pull:** 
pulls updates from remote repository