*Github is a website which provides online remote services for storing code*

### 👉 To use github services
1. You should have already github account
2. You must configure 
```Terminal
git config --global user.email "your-email@example.com"
git config --global user.name "Your Name"
```
3. Now in git-bash check:
```Git-bash
git config list
```
4. Set us SSH keys . [Open GitHub](https://github.com) then go to settings and then SSH keys and follow it.
5. *git remote -v* : Used to tell us the remote location where commit will added(generally location to github repo)
```Terminal
git remote -v
```
💅But When are are first time then,
```Terminal
git remote add origin https://www.github.com
```
6. *git branch -M main* : Used to erase name of current file and named main is assign to it
```Terminal
git branch -M main
```
7. *git push main origin* : 
```Terminal
git push origin main
```
#### Setup an upstream remote :
Setting up an upstream remote is useful when you want to keep your local repository up to date with the remote repository. It allows you to fetch and merge changes from the remote repository into your local repository.
To set up an upstream remote, you can use the following command:
```Terminal
git remote add upstream <remote-url>
```
or 
```Terminal
git remote add -u <remote-url>
```
8. 
 ```Terminal
   git push -u origin main
   ```

9.
```Terminal
git clone https://github.com/adityapandey1025
```