To start working on the database, you'll need to have knowledge on a few subjects and have some tools ready on your machine. This chapter will not go into detail on how things work, but will instead provide you with some links to learn more about these topics or tools.

## Knowledge
The most important topic to have knowledge on is **Python**. This programming language is used to run the database helper, and is a very versatile and easy to learn programming language! To learn more about Python, I highly suggest [SoloLearn](https://www.sololearn.com/en/learn/courses/python-introduction) or [W3 Schools](https://www.w3schools.com/python/). They provide free lessons and helped me with quite a few different programming languages.

The second most important topic for the database is **(My)SQL**, since the database is a MySQL database. MySQL and SQL are two different things, but they are related to the database. SQL is a programming language, while MySQL is a system that houses the database. While it's not necessary to be able to write and understand SQL, it will help you greatly in updating the database helper. Again, I highly suggest [SoloLearn](https://www.sololearn.com/en/learn/courses/sql-introduction) and [W3 Schools](https://www.w3schools.com/sql/default.asp) to learn more about SQL. For more information on MySQL, I suggest their own [documentation](https://dev.mysql.com/doc/refman/8.4/en/what-is-mysql.html)

The last topic you need to have knowledge on is **Git**. Since this project is stored on GitHub, I'd like to assume you at least have the slightest knowledge on what Git is and what it's used for. But just in case you don't know what Git is and like to learn more, I've included this section to give you the basic explanation. Git is a [version control system](https://git-scm.com/book/ms/v2/Getting-Started-About-Version-Control). It allows you to track changes made to your files and easily save and share these changes. It gives you an overview of all the progress and changes you've made and allows you to revert any changes you've made. For a more detailed explanation, you can read more on their own website [here](https://git-scm.com/).

### Optional
Having knowledge on Docker and CMD isn't necessary, but it will make things a lot easier for yourself if you like to make any changes to the database helper.

## Tools
Aside from the tools mentioned in [Getting started](https://github.com/Zowiezo101/TheProDeoProject/wiki/Getting-started) you do not need any other tools.

### Working locally
If you want to work locally on your device instead of using Docker, you can install some extra tools to create the same environment. Working locally is a bit faster than using Docker, as there isn't any seperation between the MySQL database and Python. You do need to make some small adjustments before it will work properly though, as the environment is missing.

1. First install the following tools and make sure they are added to `PATH`:
* Python 3.12
* MySQL 8.3
2. Open cmd or powershell and use the following commands to install a mysql-connector for Python:
* `python.exe -m pip install --upgrade pip`
* `pip install mysql-connector-python`
3. Set up the database server for the database helper and make sure the server is running
4. Add the following code to `database\main.py` and replace "username" and "password" with the credentials you used to set up the database:

```
import os
os.environ["MYSQL_HOST"] = "localhost"
os.environ["MYSQL_USER"] = "username"
os.environ["MYSQL_PASSWORD"] = "password"
```

You should now be able to run the database helper locally with `python.exe main.py`. Make sure to run the python script in the same directory as `main.py` is in, otherwise the text files and SQL file cannot be found. If you want to export the database to the sql file, you need to have the location of mysqldump added to `PATH`. If you have not done this, mysqldump cannot be found and thus not used by the database helper. This is only needed for the export, all other functions will work as expected.