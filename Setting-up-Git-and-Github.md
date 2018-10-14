# Git

Git is a software system for backing up files and doing version control. Using git, you can always go back to a point when your code was working if you mess it up at a later save point.

# GitHub

GitHub is the website you are on right now. It is an online repository for storing code using the git system, but it takes it to a whole new level when it comes to collaboration on coding projects.

# Navigating Github

There are only a few parts of GitHub that you really are going to need to use.
* The tab you are currently in is the **Wiki tab** where I have made a little encyclopedia of information that is useful to our project.
* The **Issues tab** is a place where we create tasks called "issues" that we want to complete. For example, an issue might be called "write code to clean data" and then below the issue would be a conversation between project collaborators about how they are addressing that issue.
* The **code tab** is where all the files we upload to GitHub live and can be viewed
   - A branch is a version of the code. The idea between branches is that different people working on the same code can each have their own branch that they work on simultaneously. There is then a way to later on merge the changes from branches together by creating something called a pull request in the pull requests tab. Generally, you will work on your code in a branch titled "your_name" and then create a request to merge into the "master" branch when you have great code that works and should be slotted into the project. In the upper left corner of the code tab, there is a drop-down menu that says "branch: master." This is how you change what branch you are in.
* The **pull requests tab** is where requests to merge branches of code go.

# What is a commit?

A commit is a way of saving the progress you have made on a piece of code so that you can in the future refer back to that save checkpoint.

# To do: install git and get setup on GitHub

1. The first thing you are going to want to do is [click this link](https://github.com/join) and follow the simple instructions to create a GitHub account.
   * Log in to your email account and confirm your email address.
2. Next you will need to install git on your computer follow [this link](https://git-scm.com/downloads) and click on the Git install that is appropriate for your computer.
3. Open the file that it downloads and click next until you reach the "adjusting your PATH environnment."
   * IF INSTALLING ON WINDOWS select "Use Git from the Windows Command Prompt" and click next
4. Continue clicking next to the default options and then click install.
5. At the end of the installation, tick open git bash (if on windows) and allow it to run. Then close the black command prompt looking window that opens.
5. Open RStudio
6. From the "tools" drop-down menu at the top of RStudio select "shell"
7. Type the following commands into the shell window that opens and hit enter after you type each one to run it.

`git config --global user.name [Your GitHub Username]`

`git config --global user.email [The email associated with your github account]`

For example, I would run

`git config --global user.name erickarsten`

`git config --global user.email ekarsten@uchicago.edu`

Type `git config -l` and make sure your user name and email are set correctly.

If you have issues on a windows computer at this stage, try closing and reopening Rstudio or see [this troubleshooting page](https://github.com/jennybc/happy-git-with-r/issues/67)

8. Go back to the RStudio window and click on project in the upper right hand corner.
9. Click new project.
10. Click version control.
11. Click Git.
12. In the upper right hand corner of this github repository, click `fork` to create your own copy of this repository
13. In the Code tab of your cloned GitHub repository, click the green clone or download button and copy the URL
14. Paste the URL in the "repository URL" field in RStudio
15. Click the "Browse" button and select the location you want to save your Oeconomica Files
16. Click "Create Project"

# Merging updates from the master
We have structure our workflow such that you will have a fork of this repository in your github account. When you want to pull more recent code from the master branch, you will do the following:
1. Go to your repository and click on the `Pull Requests` tab, then create a new pull request.
2. Click the link to `compare across forks` and then set up the pull request so that the arrow points from `ekarsten/family-cohort` master branch to your copy of the repository: `yourname/family-cohort` and then the branch you want to merge the latest changes to
3. Click `Create Pull Request`
4. Now you have to merge the two branches. Sometimes this is super smooth and sometimes it is rough. If you have a rough version of it, that's fine, we will help you figure it out.

# Creating Branches
1. Go to the "tools" drop-down and then click `terminal` and then `New terminal`
2. Now you are going to create your own branch of this repository by typing the following code

`git branch [name of your new branch]`

3. Switch to working on that branch with the following code

`git checkout [the name of your branch]`

# Avoiding constant git sign-ins

Whenever you push code to git, you will likely be prompted for your GitHub username and password. This can become frustrating and tiresome. To avoid it, you need to create something called an SSH key which allows GitHub to authenticate that your computer is indeed you. To create an SSH key:

1. Open Rstudio and click the tools drop-down, then click "global options"

2. From the bar on the left of the global options window, click Git/SVN

3. To create an SSH key, click "create RSA key"

4. Leave the passphrase fields blank and click create

5. Click close on the next window

6. Now you should be able to click "View Public Key" in the global options window

7. Copy the key from here

8. With the key copied, go to GitHub in your web browser

9. Click on the icon in the upper right corner, and select "settings" from the drop-down menu that appears

10. From the sidebar on the left of the settings page, select the SSH and GPG keys page

11. Click new SSH key

12. Name it whatever you want and paste the key into the field meant for the key

13. Click add key and confirm your identity using your GitHub password when prompted

Now you are all set to make changes to some code. When you are ready to save, see the next section:

# Saving files in Git

There is a series of three commands you need to run to save your files in Git. First save your files with the little save icon in RStudio. Then, open the RStudio shell and run the following command to prepare files to be saved to Git version control:

`git add .`

Next you are going to create a commit. This is a way of describing what you have done since you last saved and saving those changes so that you can go back to them in the future. Run the following:

`git commit -m "a description of the changes you made"`

Finally, you want to push this code up to GitHub by running

`git push`

Now you are all done saving

#Retrieving files from GitHub

To pull changes that others have made and uploaded to GitHub, simply run the following:

`git pull`

# Useful Information
[Guide for creating an SSH key so you don't have to type your password every time](https://www.r-bloggers.com/rstudio-pushing-to-github-with-ssh-authentication/)

[Useful guide to commands in Git](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)