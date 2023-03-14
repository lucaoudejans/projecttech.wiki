# Verson control Git

On this page I'll be talking about how I version control for my web application.  

## Branches
At the moment I'm working in one branch, my **main branch** because I'm working on my own and know when and what's working (or not) I know when I can push my work to git. On the main branch is the newest version.

## Commits
I commit in my terminal. I try to commit when I make changes because then the version is up to date. 
How I commit in terminal:
* git status
* git add .
* git commit -a -m "message"
* git push

It's important to write commit messages in correct grammar, make it short and clear. After reading an [article](https://cbea.ms/git-commit/) I realized that I was committing vague before. Ever since I made rules for myself when I commit:
* explain what changed
* keep it short but clear
* give a title in caps under 50 letters
* begin with a capital letter
* don't end with a period

## Problems, SSH key and personal access token
I experienced some issues when I first wanted to use terminal to commit to git. My GitHub wasn't connected properly so I wasn't able to use it. After a few days this was resolved with a personal access token. I also made an SSH key 

# Sources
* [Git branches](https://www.atlassian.com/git/tutorials/using-branches#:~:text=In%20Git%2C%20branches%20are%20a,branch%20to%20encapsulate%20your%20changes.)
* [Commit message](https://cbea.ms/git-commit/)
