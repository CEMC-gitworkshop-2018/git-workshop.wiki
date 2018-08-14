# Using github to host your course

Not only can github be used to provide a place for your students to submit assignments, but you can also use it to host your course content.  

* Create a repository within your organization for your course content
* If you don't mind that it is completely open, you can simply create a public repository.  If you want to provide some access control, you can make it private but provide read access to students within your organization.  Note that even a public repository would only be open for reading.  Only those with write access can modify its content (with the exception of being able to post issues)
* When you push code into your repository, it will show up in the code tab fully syntax highlighted without extra work from you.  All you need to do is make sure the file extension is correct.
* The wiki tab is a great place for you to host your course documents.  Wiki uses markdown (but supports a host of other wiki languages).
* Use your issue tracker for discussion...Since all your students can create issues, you can actually use it like a discussion board.
* You can host a website through your repository (client side code only).  This is done using github pages (more below)

## Code tab

* Create a repository on github (intialized with a readme and .gitignore)
* Clone the repository (can be done via an ide or github desktop or command line)
* This will create a folder on your local machine
* Place your source files into this folder (you can also have subfolders)
* To publish to github simply add, commit and push to your github remote.

## Wiki

* Here is a template for creating a basic home page.  This page is mostly links out.  
* If the link (contained between the round brackets) begins with http or https, then it is external.  If it does not, then it is internal to the repo's wiki.  
* When you are ready to write an assignment or addenda or whatever, simply login to github and click on the link.  It will bring up an editor for you.

```markdown


* [Course Addenda](Course-Addenda)
* [Course Notes](https://example.com)


## Labs

* [Lab 0](Lab-0)
* [Lab 1](Lab-1)
* [Lab 2](Lab-2)

## assignments

* [assignment 1](assignment-1)
* [assignment 2](assignment-2)
* [assignment 3](assignment-3)

### Some wiki organizational tips:

* Create a private repository and write up things you may wish to keep around (possibly alter) from semester to semester... this could include things like assignment writeups, testers, lab write ups.  When you need it, simply pull up the appropriate file/wiki page from private repo and copy into the one for your current course repo
* For your course wiki home page, create a set of links to all your docs for term (you can always adjust).  Some documents will have a single semester life, while others may be around for years.
  * for multi-semester documents that you don't plan to change from term to term (for example, maybe you have a guide for documentation), create a separate repository either under your individual account or organization which can be read by anyone with the appropriate access.
  * provide a link to that instead of to a local page
* When a new term occurs, simply copy and paste your home page, any multi-semester docs will still be there, new docs can be created by simply clicking on link and filling in the page.


## resources

* [debugging guide](debugging)
* [animation](https://example.com)

```


## Issue

Use it like a forum... everyone who can read can discuss.  

## Github pages

You can host a client side only website through github (ie if you are just doing plain html/css/js, then you can host it on github).  It is one of the easiest ways to find a place to host your website
* To do this: 
    * create a gh-pages branch or
    * create a Doc folder in your master branch or 
    * just use your master branch 
* Go to your repo settings
   * scroll down to specify where your web content is.
* your website is at 
    * ```userid.github.io/reponame``` if your repo is in your individual account  
    * ```organizationName.github.io/reponame``` if your repo is in your organization account





