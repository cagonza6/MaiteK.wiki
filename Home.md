# MaiteK


## Welcome
MaiteK is the Core of a lightweight application that consists of several modules (or intended to have more than one). The name is a word-game: I like software and laboratory equipment with female names and it also sounds like : "My Tec", but I prefer to call it "Maite" because it is a female Spanish name, and the name of a friend of mine who helps me with several projects. For a similar reason the upload/download application is called Valesca.  

ref: http://www.phdcomics.com/comics/archive.php?comicid=1467

## What's the point?

Simple, Maite appeared as the needed of a set of applications with very specific functionalities and able to share account with an existing forum in a very simple way. That is how Maite was born. 

There are several bug trackers, and upload/download galleries that one could install, they are very good, but sometimes they are not easy to integrate with other applications or sometimes thy are complicated for users with low experience or are not really into software. Also, the most of the time their can not share the same user database with other applications.

## How does it work?

Maite has its own database to keep user's information like username, password, email, etc. like a normal application would do, that is not genius or new. What Maite can do, is to use an external database as a source of information: username, password and email. If that option is active, the accounts from the external DB be transfered and saved in Maite's DB for the user to login. If a user changes the email or password in the external DB, the data will be transferred to Maite during the next login.  
The most crytical part of the process consist of the comparison a given password that should match the soted version for different possibilities of the externalDB, that job is carried by a library from Vanilla Forums (I did not program that, https://vanillaforums.org/) with small modifications that can compare passwords with different hash methods for different applications. What "new" (if it can be called like that) is the transfer engine.  

Something important is that Maite is programmed using the framework Slim3 (http://www.slimframework.com/).

## Bug Jar

This is the issue tracker of the application that is easy to configure, it has very basic functionalities. It can be configured to have different categories, statuses and priorities for the bugs. There al also some features planed such as statistics.


## Valesca

VALuable Extension to Share Content and Administrate it: is a basic upload/download gallery. It has some configurations for categories and tile type and statistics.

## Are there missing features?

Yes:  
* add option to edit user configurations
* remove the soliton structure of the database
* add a decent session manager
