# Using github to host your course

Not only can github be used to provide a place for your students to submit assignments, but you can also use it to host your course content.  

* Create a repository within your organization for your course content
* If you don't mind that it is completely open, you can simply create a public repository.  If you want to provide some access control, you can make it private but provide read access to students within your organization.  Note that even a public repository would only be open for reading.  Only those with write access can modify its content (with the exception of being able to post issues)
* When you push code into your repository, it will show up in the code tab fully syntax highlighted without extra work from you.  All you need to do is make sure the file extension is correct.
* The wiki tab is a great place for you to host your course documents.  Wiki uses markdown (but supports a host of other wiki languages).
* Use your issue tracker for discussion...Since all your students can create issues, you can actually use it like a discussion board.
* You can host a website through your repository (client side code only).  This is done using github pages (more below)



# Github pages

You can host a client side only website through github.  It is one of the easiest ways to find a place to host your website
This is done by specifying a branch within your repository for this purpose.Simply put the files you want within this branch and you get a website.  
If you are doing a web unit, this is one of the simplest ways for you to host your student's work... they simply have to setup the branch and push their web page files into that branch.

# Some organizational tips:

* Create a private repository and write up things you may wish to keep around (possibly alter) from semester to semester... this could include things like assignment writeups, testers, lab write ups.  When you need it, simply pull up the appropriate file/wiki page from private repo and copy into the one for your current course repo
* For your course wiki home page, create a set of links to all your docs for term (you can always adjust).  Some documents will have a single semester life, while others may be around for years.
  * for multi-semester documents that you don't plan to change from term to term (for example, maybe you have a guide for documentation), create a separate repository either under your individual account or organization which can be read by anyone with the appropriate access.
  * provide a link to that instead of to a local page
* When a new term occurs, simply copy and paste your home page, any multi-semester docs will still be there, new docs can be created by simply clicking on link and filling in the page.

