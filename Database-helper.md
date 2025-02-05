An explanation on the database helper (database development environment) and how it works.

## Introduction
The database development environment, also called the database helper, is a Python project used to import and export the database to a set of text files. While the database helper is not necessary to work on the database, it may help create a better overview by showing information from multiple linked tables in a single place.

When the database helper exports the database, it writes nearly all tables to seperate text files (except for the table `user`, and `activities` which is merged with table `activity_to_event` in the activity text files). The records in these files includes extra information from some other tables as well.

## How to use
The database helper works by reading and executing commands given in `database\main.py`. These commands tell the database helper which tables to import to/export from text files and for what available languages. The default commands in `database\main.py` are to import the text files in all avaiable languages to the database and then export the database back to the text files for verification.

Before successfully running the database helper, the database server needs to be accessible. You can start the server with `docker compose -f docker\compose-database.yaml up -d` from the root directory. The `-d` switch isn't necessary, but it tells docker to run the database server in the background and thus allowing you to use the CMD for further commands.

To run the database helper, run the following command from the root directory:
- `docker compose -f docker\compose-python.yaml up`

This will start up the docker container for the database helper, run the python script and shut down the docker container after finishing the script. Starting up the docker container for the first time will take quite a while, after that Docker uses a lot of cached information. The script itself can take a while too, depending on the commands given in `database\main.py` and the amount of data in both the database and the text files. Keep in mind that you won't see any Python errors or warnings in the CMD terminal when you run this container in the background with the `-d` switch.

**Important**
This section is only applicable when you are using Docker to run the database helper and are not working locally. If you work locally the Docker commands will not work.

**Important**
When working with the text files to update the database, avoid using the `;` symbol in regular text. The database helper will recognize `;` as a seperator and no longer correctly read your data. It's also important to keep the first line in the text files, as they allow the database helper to understand the structure of the text files.

## Python commands
Commands are added using the `CommandHandler` class from `database\src\commands.py`, as can be seen from the sample file `main.py_sample`. You'll need to create a seperate command handler object for every language you want to work with. Use `execute_commands` to pass an array of commands for the selected language. 

### Commands:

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

### Tip: 
Try to keep the following suggestions in mind when using different commands than the default:
- Try to seperate read and write commands, and execute the read commands first. By importing the text files to the database and then exporting the database back to the text files, you can check the text files to see if there were any problems with the process.
- Read/write the link tables first and then the main tables. If you use any text file commands (see explanation below), these commands may create, delete or merge records in linked tables as well if necessary. Therefore the linked tables need to have up-to-date values to prevent incorrect data.
- Read/write tables for the other languages first and then for the default language. This is for the same reason as for the link tables, as the tables for other languages are linked to the tables for the default language.

## Text file commands
When creating new records or deleting records in any of the main tables, the linked tables need to be updated as well. To make this process a lot easier, I've added text file commands to the database helper for the main tables. These commands are simple symbols added to the ID of records in the text files, to instruct the database helper to add/copy/delete or merge the corresponding records. These commands will NOT work on text files for link tables or other languages, only for the main tables and default language.

### Commands:

| Command | Symbol | Description |
| --- | --- | --- |
| New | `-1` or empty | By leaving the ID field empty or using a `-1` as ID, the database helper will create a valid and unused ID for this new record. |
| Delete | `-` | By adding a `-` sign to the ID field, the database helper will delete this record and any related records in link tables. | 
| Copy | `*` | By adding a `*` sign to the ID field, the database helper will make a copy of this record and any related records in link tables. |
| Merge | `+[ID]` | By adding a `+` sign and another ID to the ID field, the database helper will try to merge this record and any related records in the link tables to the record with the selected ID. |

### Examples

#### New
```
NAME (-1) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```
or
```
NAME () [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```

***

#### Delete
```
NAME (ID-) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```
or
```
NAME (-ID) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```

***

#### Copy
```
NAME (*ID) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```
or
```
NAME (ID*) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```

***

#### Merge
```
NAME (ID1+ID2) [BOOK_START_ID BOOK_START_CHAP:BOOK_START_VERS - BOOK_END_ID BOOK_END_CHAP:BOOK_END_VERS]
	{DATA}
```
	
**Important**
When using the merge command, a record is merged from ID1 to ID2 and not the other way around. So any records linked to ID1 are updated to link to ID2.

## Structure
This section will provide a short description of all the files of the database helper and their purpose:

```
|- files			Text file directory
|  |- translate_nl		Directory for all Dutch text files (default language)
|  |- translate_en		Directory for all English text files
|- sql				SQL file directory
|  |- bible.sql			The SQL file used to import/export the database
|- src				Python source file directory
|  |- checks			Containing all source files related to checking the database
|  |  |- __init__.py		Used to mark directory as Python package
|  |  |- database_check.py	Unfinished stub for checking the database contents
|  |- database			Containing all source files related to accessing the database
|  |  |- __init__.py		Used to mark directory as Python package
|  |  |- database_copy.py	Handles all database copy actions
|  |  |- database_empty.py	Handles all database delete actions
|  |  |- database_get.py	Handles all database get actions
|  |  |- database_insert.py	Handles all database insert actions
|  |  |- database_merge.py	Handles all database merge actions
|  |  |- database.py		Parent file for all the other database_\*.py files
|  |- objects			Containing all source files related to text files
|  |  |- __init__.py		Used to mark directory as Python package
|  |  |- activities.py		Handles all activity related actions
|  |  |- blogs.py		Handles all blog related actions
|  |  |- books.py		Handles all book related actions
|  |  |- events.py		Handles all event related actions
|  |  |- items.py		Base class for the other files in this directory
|  |  |- locations.py		Handles all location related actions
|  |  |- notes.py		Handles all note related actions
|  |  |- peoples.py		Handles all people related actions
|  |  |- sources.py		Handles all source related actions
|  |  |- specials.py		Handles all special related actions
|  |- __init__.py		Used to mark directory as Python package
|  |- commands.py		Handles the commands given in main.py
|- __init__.py			Used to mark directory as Python package
|- main.py			Main file ran by Python, used to put commands in
```
