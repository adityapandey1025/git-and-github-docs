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
* Paste the below code in terminal
```Terminal
ssh-keygen -t ed25519 -C "your_email@example.com"
```
* Now this will shown to your terminal : *Generating public/private ALGORITHM key pair* 

* Now   this will shown to your terminal :*Enter file in which to save the key (/c/Users/YOU/.ssh/id_ALGORITHM)*  :[Press enter]

* Now this will shown to Your terminal :
> Enter passphrase (empty for no passphrase): [Type a passphrase]
   Enter same passphrase again: [Type passphrase again]

* Now use below command to read content of the public git folder and copy it.
```shell
 clip < ~/.ssh/id_ed25519.pub
# Copies the contents of the id_ed25519.pub file to your clipboard
```
 *  Follow this step Finally. ![[Pasted image 20250826200018.png]]


 4. *git remote -v* : Used to tell us the remote location where commit will added(generally location to github repo)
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