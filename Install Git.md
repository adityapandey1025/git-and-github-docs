### Through Windows

1. Open Window Terminal and write 
```terminal
winget install --id Git.Git -e --source winget
```
Then set up and then go to git-bash terminal after installation
```git-bash
git --version
```

### Through Ubuntu(Linux)
### **On Ubuntu (Linux)**

Open ubuntu terminal:
1.Update your package list:
```ubuntu
sudo apt update
```
2.Install Git
```ubuntu
sudo apt install git
```
3.Check it:
```ubuntu
git --version
```

### Git Commands

**Note :** ***Folder Directory and repository(repo) are the same thing. only their terminology are different.***

*After installation of git , First command you should try in git-bash is*
```Git-bash
git --version
```

Then you write
```git-bash
git config --global user.name "xyz"
git config --global user.email "abc@gmail.com"
```

The above command tell u that xyz having email abc@gmail.com commit somethings changes in code

**List of Commands**

1. To check the version of git
```git-bash/VS Terminal
git --version
``` 
2. To check the repostory or folder is already set to git 
```terminal
git status
```
### Now commiting a file
3. Go to directory whose folder make into repository
~~~terminal
cd "C:/users/" -> Go to folder location (don't use this location)
~~~~

3. To initialize a folder for commit
~~~Terminal
git init
~~~
    This Creates a **new empty Git repository** in your current folder.
    
- It makes a hidden folder called `.git/` which stores all version history, commits, branches, etc.
    
- After this, Git starts tracking that folder.

4. Git add : - Stages files (prepares them to be saved in the next commit).
    
- Think of it as: **“Hey Git, I want these changes included in my snapshot.”**
    
- Files don’t actually get saved yet — just _marked_ for commit
```Terminal
git add file.txt
```


```Terminal
git add .
```

5. *git commit* : - Actually saves a snapshot of the files you added with `git add`.
- Commits go into Git’s database permanently (until deleted).
- Each commit has:
    - a unique ID (SHA hash)
    - your name/email 
    - a message describing the change
    ```Terminal
    git commit -m "First commit takes place"
    ```

5. *git log* : It send u all details inside ur folder with commitment person username email id and message during commitment
```Terminal
git log
```

```Terminal
git log --oneline
```

6. *Setting vs code as default terminal for vs code*
```Terminal
git config --global core.editor "code --wait"
```
### 👉 There are many files like `*.env` which contain important links, passwords, and keys. You don’t want to make these public on GitHub because your data could be exposed. To prevent this, a special file called `.gitignore` is created, and inside it you add `*.env`, so that your `.env` files are not uploaded to GitHub.

### 👉 If you want to create empty folders for future use, Git will not track them because Git only tracks files, not empty folders. To overcome this, you can create a placeholder file (commonly named `.gitkeep`) inside the empty folder. This ensures that Git includes the folder in version control.

7. *git branch* : Used to see git all  branches
```Terminal
git branch
```
8. *git branch <branch_name>* : Used to make a branch 
```Terminal
git branch new-branch
```
9. *git switch <branch_name>* : Used to switch between various available branches
```Terminal
git switch new-branch
```
10. *git switch -c  <branch_name>* : Used to create another branch(if not present) and  switched to it.
```Terminal
git switch -c last-branch
```
10. *git  checkout <branch_name>* : Used to check if branch is available or not.
```Terminal
git checkout red-branch
```
11. *git merge <branch_name>* : Used to merge two branches 
```Terminal
git merge red-branch
```


### 👉🏻 Managing Conflicts
When you make changes in a file from **branch1** and commit them, and then switch to another branch and make changes in the **same file**, a conflict may occur during merging.
When you try to merge one branch into another, Git will detect that both branches modified the same part of the file differently. This creates a **merge conflict**.
To resolve the conflict, you must manually (or sometimes automatically with tools) decide which changes to keep, edit the file accordingly, and then stage and commit the resolved file.

![[Pasted image 20250823082444.png]]

12. *git branch -m <old_branch_name> <new_branch>* : Used to update name of older branch
```Terminal
git branch -m head branch1
```
13. *git branch -d  <branch_name>* : Used to dlt any branch
```Terminal
git branch -d branch1
```
14. *git diff  <hash_1>..<hash_2>* : Used to compare between two branches, two hash id .
```Terminal
git diff 4f378e5..4fhbx2
```

### 👉🏻 Git Stash
![[Pasted image 20250823090737.png]]

![[Pasted image 20250823090817.png]]

15. *git stash* : Used to temporarily store chenges without commiting them
```Terminal
git stash
```
This saves your uncommitted changes and clears the working directory.
👉 You can also add a message:
```Terminal
git stash push -m "stash made"
```
16. *git stash list* : List all stashes
```Terminal
git stash list
```
17. *git stash apply* : Apply the latest stash
```Terminal
git stash apply
```
or a specific one:
```Terminal
git stash apply stash@{1}
```
👉 `apply` restores the changes **but keeps the stash** in the list.
18. *git stash pop* : Same as `apply`, but it deletes the stash entry after applying.
```Terminal
git stash pop
```
19. *git stash drop* : Delete a stash
```Terminal
git stash drop stash@{0}
```
20. *git stash clear* : Clear all stash
```Terminal
git stash clear
```

### *👉*When you are inside a sub-branch and commit some changes, and you want to take some changes from the main branch, then you write _git merge master_. But this will cause a problem: an extra commit will be added to your repo, which is not good for developers. It doesn’t affect anything, but it doesn’t look good.  
So another command will do this: 
21. _git rebase master_ → always remember, you should only use this command when you are in the sub-branch.
```Terminal
git rebase master
```
22. *git reflog* : Used like git log --oneline
```Terminal
git reflog --oneline
```
23. *git reset --hard* : - Used to **reset the branch completely** to a previous commit.
- It discards all changes (both staged and unstaged).
- Your working directory will look exactly like that commit.
```Terminal
git reset --hard <commit_id>
```
24. *git reset --soft* :- Moves the branch pointer to the given commit **but keeps your changes staged** (ready for commit).
👍Useful if you want to redo commits without losing your work.
```Terminal
git reset --soft <commit_id>
```



