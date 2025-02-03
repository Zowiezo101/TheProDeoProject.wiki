An explanation on the database helper (database development environment) and how it works.

## Introduction
The database development environment, also called the database helper, is a Python project used to import and export the database to a set of text files. While the database helper is not necessary to work on the database, it may help create a better overview by showing information from multiple linked tables in a single place.

When the database helper exports the database, it writes nearly all tables to seperate text files (except for the table `user` and `activities` which is merged with another table). The records in these files includes extra information from some other tables as well.

## How to use
The database helper works by reading and executing commands given in `database\main.py`. These commands tell the database helper which tables to import to/export from text files and for what available languages. The default commands in `database\main.py` are to import the text files in all avaiable languages to the database and then export the database back to the text files for verification.

Before successfully running the database helper, the database server needs to be accessible. You can start the server with `docker compose -f docker\compose-database.yaml up -d` from the root directory. The `-d` switch isn't necessary, but it tells docker to run the database server in the background and thus allowing you to use the CMD for further commands.

To run the database helper, run the following command from the root directory:
- `docker compose -f docker\compose-python.yaml up`

This will start up the docker container for the database helper, run the python script and shut down the docker container after finishing the script. Starting up the docker container for the first time will take quite a while, after that Docker uses a lot of cached information. The script itself can take a while too, depending on the commands given in `database\main.py` and the amount of data in both the database and the text files. Keep in mind that you won't see any Python errors or warnings in the CMD terminal when you run this container in the background with the `-d` switch.


### Python commands
Commands are added using the `CommandHandler` class from `database\src\commands.py`, as can be seen from the sample file `main.py_sample`. You'll need to create a seperate command handler object for every language you want to work with. Use `execute_commands` to pass an array of commands for the selected language. 

#### Commands:

| Command | Description | Notes |
| --- | --- | --- |
| read_[table] | Insert data from the corresponding text file into this main table | Only for selected language |
| read_[table]\_to\_[table] | Insert data from the corresponding text file into this link table | Most commands are only available for the default language (Dutch) |
| read_types | Insert data from the type text files into the type tables | Language doesn't matter |
| read_all | Insert data from the text files into the database | Only for selected language |
| write_[table] | Write corresponding text file with data from this main table | Only for selected language |
| write_[table]\_to\_[table] | Write corresponding text file with data from this link table | Most commands are only available for the default language (Dutch) |
| write_types | Write type text files with data from the type tables | Language doesn't matter |
| write_all | Write text files with data from the database | Only for selected language |
| reorder_database | Regenerates IDs for the main tables. Can be useful after items have been deleted and gaps appeared with IDs in the database. | Applies to all languages |
| import_database | Imports the database from the SQL file | Applies to all languages |
| export_database | Exports the database to the SQL file | Applies to all languages |
| prepare_translation | Creates directory structure for the selected language | No effect if directories already exists |

#### ***Tip***: 
Try to keep the following suggestions in mind when using different commands than the default:
- Try to seperate read and write commands, and execute the read commands first. By importing the text files to the database and then exporting the database back to the text files, you can check the text files to see if there were any problems with the process.
- Read/write the link tables first and then the main tables. If you use any text file commands (see explanation below), these commands may create, delete or merge records in linked tables as well if necessary. Therefore the linked tables need to have up-to-date values to prevent incorrect data.
- Read/write tables for the other languages first and then for the default language. This is for the same reason as for the link tables, as the tables for other languages are linked to the tables for the default language.

### Text file commands

* How does it work

## Structure

* What files are used and what do they do?
