To start working on the website, you'll need to have knowledge on a few subjects and have some tools ready on your machine. This chapter will not go into detail on how things work, but will instead provide you with some links to learn more about these topics or tools.

## Knowledge
To at least understand the website, you will need to know each of the following programming languages:
* **HTML** Describes the layout of the webpages (Learn with [SoloLearn](https://www.sololearn.com/en/learn/courses/html-introduction) or [W3Schools](https://www.w3schools.com/html/default.asp))
* **CSS** Describes the style of the webpages (Learn with [SoloLearn](https://www.sololearn.com/en/learn/courses/css-introduction) or [W3Schools](https://www.w3schools.com/css/default.asp))
* **Javascript** Used for client-side code (Learn with [SoloLearn](https://www.sololearn.com/en/learn/courses/javascript-introduction) or [W3Schools](https://www.w3schools.com/js/default.asp))
* **PHP** Used for server-side code (Learn with [W3Schools](https://www.w3schools.com/php/default.asp))
* **SQL** Needed to access the database (Learn with [SoloLearn](https://www.sololearn.com/en/learn/courses/sql-introduction) or [W3Schools](https://www.w3schools.com/sql/default.asp))

The last topic you need to have knowledge on is **Git**. Since this project is stored on GitHub, I'd like to assume you at least have the slightest knowledge on what Git is and what it's used for. But just in case you don't know what Git is and like to learn more, I've included this section to give you the basic explanation. Git is a [version control system](https://git-scm.com/book/ms/v2/Getting-Started-About-Version-Control). It allows you to track changes made to your files and easily save and share these changes. It gives you an overview of all the progress and changes you've made and allows you to revert any changes you've made. For a more detailed explanation, you can read more on their own website [here](https://git-scm.com/).

### Optional
While not fully necessary, it's useful to have some knowledge on Docker, and adviced to to know more about CRUD APIs and the used Javascript libraries mentioned in [Directory structure and code](https://github.com/Zowiezo101/TheProDeoProject/wiki/Website-description).

## Tools
Aside from the tools mentioned in [Getting started](https://github.com/Zowiezo101/TheProDeoProject/wiki/Getting-started) you only need to have a browser to access the website that can install the extension called "Xdebug Chrome Extension". Chrome is a great suggestion, but you should also be able to use Brave, Firefox and Edge (though some parts of the website may behave differently as not all browsers support all technologies used).

### Working locally
While it is possible to work locally on the website and set up a local webserver, it is adviced to use Docker instead. While setting up a local webserver is not very difficult, it does take quite a few steps and depends on the software and OS that you are using. If you really want to run the webserver locally, there are many tutorials on the internet that you can use. The website needs Apache, PHP and a MySQL database to run, so keep this in mind when looking for tutorials.

### Debuggin the website
To properly debug the website I suggest using VS Code, as I've already made a debugging profile for the website. The profile depends on an extension called "PHP Debug" that allows you to easily debug the PHP code using Xdebug. Go to http://localhost/ after starting the website helper and you should be able to debug the PHP code from Visual Studio Code.
