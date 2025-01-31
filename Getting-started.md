# What do you need
Before you start, I suggest having the following software installed on your computer:
* [GIT](https://git-scm.com/downloads) or any version control software that supports GIT (For example [SmartGit](https://www.syntevo.com/smartgit/))
* [Docker](https://www.docker.com/), which also installs the necessary WLS (Windows Subsystem for Linux) in case of Windows.

Some other suggestions which are optional but highly adviced:
* [Visual Studio Code](https://code.visualstudio.com/). An IDE that supports languagues like PHP, Javascript, HTML, CSS and Python, but also has integrations with GIT, xDebug and Docker.
* A texteditor like [Notepad++](https://notepad-plus-plus.org/)

## Version Control Software
If you use an IDE that also supports GIT, you do not necessarily need extra version control software. If you do decide to use the version control software integrated in an IDE, there's a chance you need to manually load the submodules with the commands `git submodule init` and `git submodule update` in the main repository. This only needs to be done once for the submodules to be properly registered by the IDE

## Docker
Docker is used to create a virtual environment on your computer. This allows you to have all the necessary tools to run a webserver and MySQL server on your computer, without actually installing all these tools. After installation the PC will need to restart and if you use Windows it will ask you to install WSL (Windows Subsystem for Linux). Docker will not work without this on a Windows computer, so you need this component.

To find out more about Docker and how it works, I suggest reading some more information [here](https://docs.docker.com/get-started/docker-overview/).

### Optional
- You can log in with a Docker account, but this is not required for Docker to work properly
- Some IDEs have an integration or extension to use Docker from the IDE itself. 

## How to set it up
1. Clone this repository
2. Copy `./website/sample.env` and rename the copy to `.env`
3. Open  `.env` and choose a username and password you would like to use for the database. These credentials will be used when setting up a database server for the website.
4. Repeat steps 2 and 3 with `./database/sample.env`. The database credentials for the `./database` environment don't have to be the same as those for the `./website` environment as these databases do not communicate and these are two seperate environments.
5. go to `./website` and run the command `docker compose up --build` to build the website development environment
6. go to `./database` and run the command `docker compose up --build` to build the database development environment

You now have the bare bones development set-up to start working on both projects, though you will need to do some more work to have all components working properly. 
* For the Google Maps API on the website, you will need to generate an API key. How to do this, is explained [here](https://developers.google.com/maps/documentation/javascript/get-api-key). Without this key, the worldmap data will be loaded, but not the map.
* To have the contact form working properly, you need to insert login credentials to be used for sending emails. If you have a Google account, this won't work by using your own credentials. You can create a special password [here](https://myaccount.google.com/apppasswords) to be used by PHPMailer and use smtp.gmail.com as `EMAIL_HOST`.

### Important
Keep in mind that the development environments for ./database and ./website do NOT communicate with each other. These are two seperate environments placed in a single repository. The only moment where there is any form of communication, is when the website development environment is being initialized and the MySQL file in ./database/sql is read to populate the database for the website. Any changes you make to the database for the website are NOT saved in the database development environment. This allows you to test the website with different database information without breaking the database development environment.