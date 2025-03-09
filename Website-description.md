This chapter will give an explanation on the website source code and the directory structure.

## Directory structure
Understanding the directory structure will greatly help you understand the source code. This section of the page will provide a short description of all the directories and their purpose, further sections will go into more details for certain directories.
```
|- www
|  |- api			This folder contains the code for the API, 
|  |				which is used to communicate with the database
|  |
|  |- css			This contains all the CSS files that are used for the different colors. 
|  |				In case you haven't noticed yet, there are 6 
|  |				different colors used throughout the website. 
|  |				Each page is styled using one of the 6 colors.
|  |
|  |- img			All the images used on the website, which is 
|  |				currently just the logo and the background of the homepage.
|  |
|  |- locale			JSON and PHP files for localisation of the website. 
|  |				The plan is to someday use JSON files for this 
|  |				and have one JSON file per language for the website.
|  |
|  |- src			The actual source code! More information on the 
|  |  |				structure of this folder further below.
|  |  |
|  |  |- modules		All web pages have been divided into "modules", 
|  |  |				parts to make it easier to repeat code and move it around. 
|  |  |				Every web page is created with the `Page` module 
|  |  |				and this module contains all the parts needed to build and fill web pages.
|  |  |
|  |  |- phpmailer		Code used to send emails.
|  |  |
|  |  |- scripts		Some extra calculations and code for specific pages.
|  |  |
|  |  |- template		Similar to the "modules" mentioned above, but used by 
|  |  |				each page for the header, navigation and footer.
|  |  |
|  |  |- tools			Some extra calculations and code for multiple/all pages.
|  |
|  |- .htaccess			An important file that tells the server how to handle different web
|  |				addresses that point to the website.
|  |
|  |- favicon*			These are just used for the icon when you favorite the website or 
|  |				create a bookmark. It's also the little icon you see when opening 
|  |				a website on a tab in your browser.
|  |
|  |- index.php			The first page for every address on the website. 
|  				Every bit of communication with the website will go through this page, 
|				except for the API. 
|  
|- settings.conf		The file that contains all the sensitive data. On webhosts this file will
				be placed outside the public_html folder, so it is practically unreachable.
```

## Database API
The API is used to retrieve information from the database in an asynchronious way. 

### Blogs
Blogs are a bit special, because it's the only type of data that can be added, updated and deleted using the API. This is done to keep the database information safe from any unwanted or unintended harm, while still being able to update the homepage with newer blog entries. 

Use the following call to respectively retrieve information for a single item and for all items, where [ID] corresponds to the blog ID:
- `GET /api/blogs/[ID]`
- `GET /api/blogs/all`

If you want to create, update or delete a blog, I highly suggest using the blog account on https://localhost/settings. If you want to use the API, use the following calls:

- `POST /api/blogs/new`
With the following JSON body:
```
{
	"title": Title of the blog, 
	"text": The contents of the blog, 
	"user": ID of the user that wants to create the blog, 
	"date": Current date in a Javascript Date String
}
```

- `PUT /api/blogs[ID]`
With the following JSON body:
```
{
	"title": Updated title of the blog, 
	"text": Updated contents of the blog
}
```

- `DELETE /api/blogs/[ID]`

#### ***Important***
When using the blog account or updating the blogs via the API, don't forget to export the database into the SQL file using the database helper. Otherwise you'd might lose your created blogs when the database gets overwritten

### Items
Use the following calls to retrieve information for a single item, where [ID] corresponds to the item ID:
- `GET /api/book/[ID]`
- `GET /api/event/[ID]`
- `GET /api/people/[ID]`
- `GET /api/location/[ID]`
- `GET /api/special/[ID]`

Use the following calls to retrieve all items from a type (books, events, persons, locations or items):
- `GET /api/book/all`
- `GET /api/event/all`
- `GET /api/people/all`
- `GET /api/location/all`
- `GET /api/special/all`

### Maps
Use the following calls to retrieve information for a single map, where [ID] corresponds to the map ID:
- `GET /api/familytree/[ID]` (Map ID is the ID of the **first** parent in a family tree)
- `GET /api/timeline/[ID]` (Map ID is the ID of the timeline)

Use this call to get a list of family trees this person is a part of, where [ID] corresponds to the item ID:
- `Get /api/people/[ID]/maps`

Use the following calls to retrieve all maps from a time (family trees, timelines, worldmap locations):
- `GET /api/familytree/all`
- `GET /api/timeline/all`
- `GET /api/worldmap/all`

## Modules
Not my best work, but this directory was an attempt to make the PHP code more object oriented and a bit similar to JQuery. `src/template/content.php` loads in all the modules that I've made and starts by creating a `Page` object and calling its `insertPage` function. The `Page` object checks the webpage that we are on and chooses a submodule depending on the page. The content is then generated by the submodule.

| Page | Submodule | Directory |
| --- | --- | --- | 
| Home | HomePage | `src/modules/HomePage` |
| Login | TabPage | `src/modules/TabPage` |
| Settings | TabPage | `src/modules/TabPage` |
| Books | ItemPage | `src/modules/ItemPage` |
| Events | ItemPage | `src/modules/ItemPage` |
| Peoples | ItemPage | `src/modules/ItemPage` |
| Locations | ItemPage | `src/modules/ItemPage` |
| Specials | ItemPage | `src/modules/ItemPage` |
| Timeline | MapPage | `src/modules/MapPage` |
| Familytree | MapPage | `src/modules/MapPage` |
| Worldmap | MapPage | `src/modules/MapPage` |
| About Us | AboutUsPage | `src/modules/AboutUsPage` |
| Contact | ContactPage | `src/modules/ContactPage` |

Most of these page submodules consists out of other submodules and even subsubmodules stored in the `Parts` folder in their respective directory. The `TabPage`, `ItemPage` and `MapPage` modules are used by multiple pages and these have a `Tabs`, `Items` and `Maps` folder respectively to store content for the seperate pages.

All modules are extensions of the `Module` class in `src/modules/shapes/Module.php`.

## Mapmaker
The Mapmaker is another attempt made by myself, but this time to create and draw familytrees and timelines. I've tried using libraries or APIs, but some people in the Bible (looking at you, daughters of Lot) didn't mind incest. This made most of the libraries and APIs unusable for me, and the remaining libraries and APIs were either paid, limited or just didn't have what I needed..

The Mapmaker API consists out of 3 Javascript files:
- `src/tools/calc.js` This file calculates the positions of every event/person in the timeline/familytree.
- `src/tools/draw.js` This file draws every event/person and the connection lines for parent-child relations, but also the buttons for zooming, downloading and the information modal.
- `src/tools/view.js` This file contains functions and calculations used to zoom and pan in the timeline/familytree, but also to download the created timeline/familytree as an SVG file.

It's not perfect, but I had to create this API from scratch. The calculations are slightly bugged, as for the larger familytrees there are large gaps between people from the same generation. It's very difficult to debug this, as there is a lot of recursive calculations being done and the tree is VERY big. If there ever is a library or API that does the job, I highly suggest using that instead.

## settings.conf
`settings.conf` is a PHP file in disguise. When you open the file with a text editor, you can see that most of the variables are set using the global `$_ENV` variable. This global variable is populated by docker with the contents of the `.env` file you've created to get the whole project working.

When the website is moved to a webhost, the `$_ENV` variable is unknown or unset and either must be set by configuring the webhost to set this var, or by editing the `settings.conf` file to use hard-coded string values instead. This is only necessary for the `settings.conf` file on the webhost.

