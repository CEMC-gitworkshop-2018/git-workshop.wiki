
# Introduction

* Christina Kemp
* Catherine Leung

# Git Vs. Github

* git is a revision distributed revision control system.
* github provides a web interface that makes working together using git easier to do.

## Revision Control systems

* CVS
* SVN
* git
* mercurial
...

There are many out there.  recently git has become very popular
![](https://cdn-images-1.medium.com/max/2000/1*1r4Gv_Mudl61IM_X89pCdw.png)

## Git

* distributed (no central server)
* fast
* think of it as version file system


## Github

* A company that provides an online repository tool (github.com)
* Free (as in beer) for open source projects
	* If you want your work to be open to the world, it is completely free without any application process
	* Pay for privacy (or apply for free private repos for education purposes)


**Session 1 is almost entirely about using Github and very little if anything about git.  Session 2 will be a more advance talk about git itself**

# Github

## Account types

* Individual
	* Everyone (you, your students) who uses github to store their work needs an individual account.
	* Use your work related email to do this.  The education program has gotten more exacting about checking this in recent years
        * Free to create an account

* Organization
	* Each Individual account can own or belong to 0 or more organizations
	* Organizations provides tools for mass management of repositories hosted under the organization
	* Organizations is an idea, not an actual organization.
		* you can create a different organization for each course you teach
        * Free to create an organization
        * Free to host projects within organization publically (ask github education for free private repos under your organization)
	* **You need an organization if you want to use github classroom**


## Repository

* A collection of files and tools for a project.
	* Access control is handled at the repository level (who can read/write/admin it)
	* How to organize what goes into each repo is up to you
		* One repo per student per assignment
		* One repo per student per course
		* your choice

* Each repository belongs to an individual or organization.
	* the owner has admin rights to the repository
		* for organizations, the owner of the org can dictate who has admin rights to a repo
	* admin can dictate who has what type of access
	* be careful about granting admin rights to your students.  it means they can delete the entire repo if they wanted to or grant access to whoever they want.

* Other than the owner, other individuals can be granted various types of access:
	* read - can see but not alter the content of the repo
	* write - can alter content of the repo
	* admin - can alter access permissions to the repo as well as delete it, transfer ownership etc. 

* Each repository has:
	* place to store source files (code) 
	* a wiki 
	* an issue tracker 
	* insights (visual representation of what was committed and when, who did the committing, branches within repo, etc)
	* other project management tools

* Access generally matches the access level granted to each individual with the exception of the issue tracker
	* Anyone with read access can create issues



## Github Education

* Use [education.github.com](https://education.github.com) To get a free private repositories
	* Create an organization
	* Ask for free repositories for that organization
	* Ask for more repos than you think you will need.  For example, suppose you teach 2 classes a year, 25 students per class.  You could ask for 50 free repos (covers one repo for all students for one year).  But... if you need to keep the work around for one year, then you need another 50 for the next year.  If you plan to have invididual and group projects then you need to count those too... better to get more and not use than to get too few
	* NOTE: You can have an unlimited number of free public repositories without asking for a discount

## Github Classroom

* Use [classroom.github.com](https://classroom.github.com) for mass repository creation
	* Create an assignment using github classroom will create a link.  
	* student clicks on link to create a repository under your organization
	* You can upload a roster, when students click link they choose who they are from roster list
	* their userid (bearbear32) gets associated with name
	* Can look up in classroom roster management to see who is who
	* But...there is an easier way

* Best Practice:
	* For indivdual assignments, create a group assignment(not typo) with a maximum of 1 team member
	* ask user to enter their real name for the team
	* When repo is created, their real name will be part of repo name
	* Easy for you to find within your organization with repository filter

## Organization Settings

* Your organization has a few settings that you should alter for use with your school work:
  * In **Member Privileges** Change the following:
    * uncheck Repository Creation
    * change **Repository permissions** to "None" for your organization members.  Your students will become members of your organization when they create repositories, if you don't change this, they will be able to see into each other's repositories.  
       * Note that there are articles that say if you use github classroom, it will actually change this setting to none for you. Unfortunately this wasn't something I could test as all my organizations were set up long ago.  It is a good idea to just check to make sure that it is properly set.


     








 


