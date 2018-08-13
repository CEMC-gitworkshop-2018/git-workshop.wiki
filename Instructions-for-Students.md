This lab is not worth any marks but must be completed in order for you to submit your assignments

### Create a private repository (repo for short) for the course.

1. If you do not have a github account, please create one first:
  [get your github id](https://github.com)
2. Once you have your github id, go to the link provided in your lab 0 announcement on myseneca to create your private repository for this course.  **FOR YOUR TEAM NAME USE YOUR REAL NAME.  I need this to find you in the grading roster**.  (I had to provide the link through myseneca to hide it to avoid non-students from creating repos... sorry about this)

![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-g.png)

3. Go to https://github.com/seneca-dsa555
  * You will now see two repos, one for the course (dsa555-s18) and one named s18-***your name***.  The repo named after you, is your private repo.  Only you and I can see that repository.  It is what you will use for the rest of this lab

NOTE: I will only look at work in the repos created through the method described above.  If you create your own repository under your account, I will not grade that work.  If you create public repository to host your work that will be a violation of academic policy (ie cheating).

### Creating a .gitignore and README file

When you go to your repo you should see something similar to the following:
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-a.png)

Your repo is currently empty.  Start by creating a .gitignore file.  This file will help prevent you from accidentally uploading binaries (executables, object files, etc.).  git does not handle binaries well and you should always avoid accidentally uploading them into your repo as it will make it slower for you to clone/push/pull.  

* click the .gitignore link in the first box
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-b.png)
* this will bring up an editor in the browser.  Type the following into the editing menu:
```
a.out
*.exe
*.obj
*.o
```
Feel free to add other binaries that you don't want git to track.  this is essentially just a list of files that git will not store a history of.
* save the file by hitting the green button at the bottom
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-f.png)
* this will bring you back into a page with your code tab open.  You will see something like this:
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-c.png)
* hit the link at the top of that page that says s18-***yourname***

* this will bring you to a screen that looks like this:
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-d.png)
* hit the ```Add a README``` button.
![](https://scs.senecac.on.ca/~catherine.leung/img/lab0-e.png)
* Edit the file by putting in:
  * your name
  * seneca userid

* save the file.  

when you go back to your repos code tab, you should now see two folders in your repo.  A .gitignore and a README.md

### Setting up your matrix environment

* Create a folder called dsa555 (mkdir dsa555)
* cd into the dsa555 folder (cd dsa555)
* https clones will work on the new matrix cluster and its probably simpler to do.  You will have to supplies credentials everytime though so that could be annoying.  You may want to consider doing a [proper ssh setup](https://help.github.com/articles/about-ssh/) and cloning through ssh instead.
* clone the dsa555-s18 repository (as you are only pulling from this repo, it probably matters less if you use https or ssh): 
  * [using ssh](git clone git@github.com:SENECA-DSA555/dsa555-s18.git)
  * [using https](git clone https://github.com/SENECA-DSA555/dsa555-s18.git)
* clone your own repository (this one you should probably use ssh... but it is extra initial work to get it setup.  I'll leave the choice to you.
  * click the green "clone or download button"
  * this opens a window that is titled either "Clone with HTTTPS" or "Clone with SSH".  hit the link to right if you want the other one.
  * click button to copy the uri from that window
  * in your matrix account (make sure you are NOT inside dsa555-s18 folder.  You should be in ~/dsa555) type:
   ```git clone ```
  * paste the uri from github after the space following 'clone'

* If you completed this properly, you will now have the following on matrix:
  * ~/dsa555/dsa555-w18
  * ~/dsa555/s18-***yourname***

* check that you did this properly.

### References:
The following videos may be useful for you to help you connect to matrix, use ftp, use ssh, compile a program, etc:

https://www.youtube.com/playlist?list=PLIwwp9w_br-43LhR_YNsb2ia9-t99fdzF

 