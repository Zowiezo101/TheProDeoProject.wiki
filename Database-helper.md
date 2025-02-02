An explanation on the database helper (database development environment) and how it works.

## Introduction
The database development environment, also called the database helper, is a Python project used to import and export the database to a set of text files. While the database helper is not necessary to work on the database, it may help create a better overview by showing information from multiple linked tables in a single place.

When the database helper exports the database, it writes nearly all tables to seperate text files (except for the table `user` and `activities` which is merged with another table). The records in these files includes extra information from some other tables as well.

## How to use
The database helper works by reading and executing commands given in `database\main.py`. These commands tell the database helper which tables to import to/export from text files and for what available languages. The default commands in `database\main.py` are to import the text files in all avaiable languages to the database and then export the database back to the text files for verification.

Before successfully running the database helper, the database server needs to be accessible. You can start the server with `docker compose -f docker\compose-database.yaml up -d` from the root directory. The `-d` switch isn't necessary, but it tells docker to run the database server in the background and thus allowing you to use the CMD for further commands.

To run the database helper, run the following command from the root directory:
- `docker compose -f docker\compose-python.yaml up`

This will start up the docker container for the database helper, run the python script and shut down the docker container after finishing the script. Starting up the docker container for the first time will take quite a while, after that Docker uses a lot of cached information. The script itself can take a while too, depending on the commands given in `database\main.py` and the amount of data in both the database and the text files. Keep in mind that you won't see any Python errors or warnings when you run this container in the background or from Docker Desktop.

### Python commands


***Tip: 
From personal experience, I can suggest that it's best to execute the read and write actions seperately from each other. First the read actions to fill the database with the written information, then the write actions to fill the text files with the processed information. This way you can check the text files to see if there are any issues or bugs, and if the read or write action fails there's not too much consequences.***

### Text file commands

* How does it work

## Structure

* What files are used and what do they do?
