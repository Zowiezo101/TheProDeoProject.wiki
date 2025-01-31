# Introduction
Welcome to the ProDeo Project wiki! This wiki is meant to provide all the necessary information for anyone who wants to help out or adopt this project. If you are thinking about adopting the project, please keep in mind that this project has been my baby for over 10 years and means a lot to me. I need to be sure that you will take good care of it and use it for something good and honest.

## Sidebar
This wiki will contain a lot of information on anything related to this project, its code, issues and other information that might be useful. You can use the sidebar to get an overview of all the different topics discussed in the wiki.

# Two projects, one repository
If you have read the README of this project, you might already know that this project consist of out of two seperate parts, each with their own development environment. This project actually used to consist out of four seperate repositories, but has been merged into one big repository to have it nicely packaged. This way I can have all the documentation, issues and other stuff in a single place instead of scattered across the four corners of the earth.

If you wonder why two parts were divided over four reposities. The development environment and the actual code were seperate parts, so I could use a webhook to upload the latest revision of the website to a webserver. Same goes for the database and its development environment. The SQL file for the database was needed to initialize the database in the website development environment, but only the SQL file and nothing more.

I used to call these development environments the database helper and the website helper and might still refer to them with those names. 
