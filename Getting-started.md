# What do you need
Before you start, I suggest having the following software installed on your computer:
* [Git](https://git-scm.com/downloads) or any version control software that supports Git (For example [SmartGit](https://www.syntevo.com/smartgit/))
* [Docker](https://www.docker.com/), which also installs the necessary WLS (Windows Subsystem for Linux) in case of Windows.

Some other suggestions which are optional but highly adviced:
* [Visual Studio Code](https://code.visualstudio.com/). An IDE that supports languagues like PHP, Javascript, HTML, CSS and Python, but also has integrations with GIT, xDebug and Docker.
* A texteditor like [Notepad++](https://notepad-plus-plus.org/)

## Version Control Software
If you use an IDE that also supports Git, you do not necessarily need extra version control software. If you do decide to use the version control software integrated in an IDE, there's a chance you need to manually load the submodules with the commands `git submodule init` and `git submodule update` in the main repository. This only needs to be done once for the submodules to be properly registered by the IDE

## Docker
Docker is used to create a virtual environment on your computer. This allows you to have all the necessary tools to run a webserver and MySQL server on your computer, without actually installing all these tools. After installation the PC will need to restart and if you use Windows it will ask you to install WSL (Windows Subsystem for Linux). Docker will not work without this on a Windows computer, so you need this component.

To find out more about Docker and how it works, I suggest reading some more information [here](https://docs.docker.com/get-started/docker-overview/).

### Optional
- You can log in with a Docker account, but this is not required for Docker to work properly
- Some IDEs have an integration or extension to use Docker from the IDE itself. 

## How to set it up
1. Clone this repository
2. Go to `docker` and copy `sample.env` to `.env`
3. Open  `.env` and choose a username and password you would like to use for the database. These credentials will be used when setting up a database server.
4. Go back to the root of the repository and run `docker compose -f docker\compose-database.yaml up -d` to set up the database server. This server will be used by both the website and the database development environment and can be found by going to "http://localhost:8080/" in your browser.
5. Run `docker compose -f docker\compose-website.yaml up -d` to build the website development environment in the background. The webserver can be accessed by going to "http://localhost:80/".
6. Go to `database` and copy `main.py_sample` to `main.py`
7. Go back to the root of the repository and run `docker compose -f docker\compose-python.yaml up` to initialize the database development environment. More on how this environment works can be found in the [database helper](https://github.com/Zowiezo101/TheProDeoProject/wiki/Database-Helper) chapter.

Keep in mind that the Docker engine needs to be turned on in order to run the commands from steps 4, 5 and 7, otherwise you'll get an error.

You now have the bare bones development set-up to start working on both projects, though you will need to do some more work to have all website components working properly. 
* For the Google Maps API on the website, you will need to generate an API key. How to do this, is explained [here](https://developers.google.com/maps/documentation/javascript/get-api-key). Without this key, you'll get to see a developers version of the map.
* To have the contact form working properly on the website, you need to insert login credentials to be used for sending emails. If you have a Google account, this won't work by using your own credentials. You can create a special password [here](https://myaccount.google.com/apppasswords) to be used by PHPMailer and use smtp.gmail.com as `EMAIL_HOST`.
* To be able to add, edit and delete blogs on the website, you will need to choose a username and password for the blog account and add these to the .env file. When building the docker container for the webserver, these credentials will be inserted into the database and ready to be used on the website.