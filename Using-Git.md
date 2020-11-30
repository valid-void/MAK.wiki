## Basic Git Commands:

[list of all Git commands](https://git-scm.com/docs)

<p> Initialize local Git repository <br> <code> $ git init </code> </p>

<p> Add file(s) to index <br> <code> $ git add <file> </code> </p>

<p> Check status of working tree <br> <code> $ git status </code> </p>

<p> Commit changes in index <br> <code> $ git commit -m "Type Comment Here" </code> </p>

<p> Commit specific file in a directory <br> <code> $ git commit -m "Type Comment Here" path/to/my/file.ext </code> </p>

<p> Push to remote repository <br> <code> $ git push </code> </p>

<p> Pull latest from remote repository <br> <code> $ git pull </code> </p>

<p> Switch branches or restore working tree files <br> <code> $ git checkout </code> </p>

<p> Clone repository into a new directory <br> <code> $ git clone </code> </p>

<p> Git show pack size: <br> <code> $ git count-objects -Hv </code> </p>

<p> Git check ignored files: <br> <code> $ git status --ignored </code> </p>

<p> Git check ignored files: <br> <code> $ git status --ignored </code> </p>

<p> Modify the most recent commit in the same branch: <br> <code> $ git commit --amend </code> </p>

<p> Show commit log (one line): <br> <code> $ git log --oneline </code> </p>

<br>

![Git Essential Workflow Diagram](https://it.mathworks.com/help/matlab/matlab_prog/srcctrl_git_diagram.png)

### How to fix .gitignore not ignoring things
[Source](https://bytefreaks.net/programming-2/my-gitignore-file-is-ignored-by-git-and-it-does-not-work#:~:text=gitignore%20file%20is%20ignored%20by%20git%20and%20it%20does%20not%20work%206&text=Some%20times%2C%20even%20if%20you,need%20to%20clear%20your%20cache.) <br>
It's a cache issue. 
1. First remove all cached items `git rm -r --cached .`
1. then add this change `git add .` 
1. and make a commit `git commit -m "Untracked files issue resolved to fix .gitignore"`. 