It is difficult to set an end goal for the website, as technologies continuously change and the website needs to stay up-to-date to remain functional. But the best description for the end-goal would be to have a website that can properly show the database in a clear and readable way. This means that the website needs to be **functional** (everything needs to work as intended, with no bugs) and **user friendly** (easy to use and to understand, without needing too much explanation on how it works).

I'm not the best designer when it comes to making things user friendly, but I did my best and hope that things are easy to use and understand. To make sure the website is functional, tests need to be executed. Below is a checklist of little tests or better said, expectations. 

## Checklist
I didn't want to make them too specific, since technology changes fast and I honestly also didn't feel like it as well.. It is suggested to go through this checklist for multiple browsers, including mobile browsers.

### Header and Footer:
- [ ] Click the icon in the top left to make sure it goes to the home page
- [ ] Click the title in the top left to make sure it goes to the home page
- [ ] Click the languages in the footer to make sure the page switches language
- [ ] Try every page in the navigation bar to make sure all the links properly work
- [ ] The pages in the navigation bar should remain in the selected language

The header and footer reuse code in all pages, so you only need to test this once.

### Homepage:
- [ ] The homepage should use the purple color scheme
- [ ] The blogs should be shown in descending order of date and time, with the newest blog on top
- [ ] All blogs should be properly displayed with title, text, date, time and the user that added the blog
- [ ] Emoji's, special characters and styling should be properly displayed
- [ ] Clicking on a name after the "Posted by" in any blog should go to the login page
- [ ] The colors of the blogs should alternate between purple, yellow, red, green and blue, starting with purple at the top

### Database pages (Books, Events, Peoples, Locations, Specials:
- [ ] The sidebar should show a button with "<<"
- [ ] Clicking the button should hide the sidebar and change the button to ">>"
- [ ] Clicking the button again should show the sidebar again and change the button to "<<"
- [ ] Clicking an item in the sidebar should load the page of the corresponding item
- [ ] Any items in the sidebar or in the table that do not have a translation in the selected language, will default to the Dutch version of the name with (NL) behind it
- [ ] When no item is selected, an explanation is shown on the right side of the page

#### Searching
- [ ] Using the searchbox should update the items in the sidebar with the given search term
- [ ] Click the filter icon to make sure it shows the filter modal
- [ ] Clicking the search button on the modal should update the items in the sidebar with the given search terms (textboxes, sliders, selects, checkmarks and book selects)
- [ ] When the search filter is updated (typing in searchbox or clicking "Search" in modal), the sidebar should refresh and show a spinner while loading
- [ ] In the search modal, text boxes should not contain any text by default
- [ ] In the search modal, sliders should be set to min and max values by default and the "Allow unknown values" set to true
- [ ] In the search modal, select boxes should be set to "All"
- [ ] In the search modal, book select boxes should be set to a non-selectable value

#### Sorting
- [ ] The selected sorting method should be shown in the color of the page theme
- [ ] The default selected sorting method is "On appearance (ascending)"
- [ ] The sorting method should be properly applied
- [ ] The sorting method remains applied even after updating the search filter

#### Pagination
- [ ] Clicking an item in the side bar should properly load the page of the item
- [ ] The number of pages should update when using the search function
- [ ] The number of pages should be the same before and after refreshing the page (with the filter saved in the session)
- [ ] The input box for page numbers should only accept a number
- [ ] The input box for page numbers should automatically change the page number to a number between 1 and the number of pages
- [ ] The input box for page numbers should be incremented with arrow key up and decremented with arrow key down
- [ ] The buttons for "first page" and "previous page" should disappear when the first page is shown and reappear when a different page is shown
- [ ] The buttons for "last page" and "next page" should disappear when the last page is shown and reappear when a different page is shown
- [ ] The "first page" button should show the first page
- [ ] The "previous page" button should show the previous page
- [ ] The "next page" button should show the next page
- [ ] The "last page" button should show the last page
- [ ] Updating the sorting method or search filter should reset the page number back to 1

#### Session settings
- [ ] When a filter is applied (typing in searchbox or clicking "Search" in modal), the filter (textboxes, sliders, selects, checkmarks and book selects) should be saved in the session. After refreshing the page, the filter should be reapplied from the saved session
- [ ] Clicking "Reset filter" should remove the filter and remove it from the session as well. After refreshing the page, the filter should not be reapplied, because it's removed from the session
- [ ] Changing the page shown, should save the page in the session. After refreshing the page, the page number should be reapplied from the saved session
- [ ] Changing the sorting method should save this in the session. After refreshing the page, the sorting method should be reapplied from the saved session

#### Detail page
- [ ] The table on the details page should not contain any empty rows or rows with empty data
- [ ] All website sources for notes should be clickable links and go to the corresponding website
- [ ] Any links to other events, people, locations and specials should be clickable links and go to the corresponding detail page
- [ ] Events should always have a table with two timelines: the global timeline and their own timeline
- [ ] Any links to maps, such as timelines, familytrees or worldmaps, should be clickable and go to the corresponding page and pan to the corresponding item in this map
- [ ] For peoples, locations and specials the first and last Bible appearance should be shown as a link. Clicking it should go to an online Bible page for the corresponding verse and in the language that the people, location or special page was viewed in.

### Map pages (Timeline, Familytree, Worldmap):
Map pages do not have the filter function like the item pages do. So no filter button, no modal and only searching using the name. Aside from this, all the other functionality for the searching, pagination and session settings should be exactly the same, just without the filter functionality.
- [ ] The sidebar should show a button with "<<"
- [ ] Clicking the button should hide the sidebar and change the button to ">>"
- [ ] Clicking the button again should show the sidebar again and change the button to "<<"
- [ ] Clicking an item in the sidebar should load the map of the corresponding item, or go to the item on a map
- [ ] Any items in the sidebar or map that do not have a translation in the selected language, will default to the Dutch version of the name with (NL) behind it

#### Timelines 
- [ ] While the timeline is loading, a spinner is shown on the right side of the page
- [ ] Clicking the first item of the map of the global timeline, should do nothing
- [ ] Clicking the first item of the map of any other timeline, should go to the detail page of that item
- [ ] Clicking any other item of the map of the global timeline, should go to the detail page of that item
- [ ] Clicking any other item of the map of any other timeline, should show a submap in a modal only if the item has a thick border
- [ ] Hovering the mouse on an event on the map should show a popup
- [ ] Clicking "HERE" on the popup should (if applicable) go to the page of the corresponding item
- [ ] Just like in the detail pages, all website sources for notes in the popups should be clickable links and go to the corresponding website
- [ ] Colors should be added to the events in case of known information (see the info popup for more info)
- [ ] Clicking the "Zoom to fit" button should show the entire map fitting in the SVG
- [ ] Clicking the "Reset zoom" button should reset the map to the original zoom level and pan back to the item it panned to after loading the page
- [ ] The "Download timeline" button should create a SVG file that will be downloaded and can be opened after downloading
- [ ] The "More information" button should show a modal with more information on how the timeline works
- [ ] When no item is selected, an explanation is shown on the right side of the page
- [ ] When the vertical size of the screen gets to small (> 576 px), an layover is shown where the timeline can't be used to due to screen/window not being wide enough

#### Familytrees
- [ ] While the familytree is loading, a spinner is shown on the right side of the page
- [ ] Clicking any item of the map of any familytree, should go the the detail page of that item
- [ ] Hovering the mouse on a person on the map should show a popup
- [ ] Clicking "HERE" on the popup should (if applicable) go to the page of the corresponding item
- [ ] Just like in the detail pages, all website sources for notes in the popups should be clickable links and go to the corresponding website
- [ ] Colors should be added to the people in case of known gender
- [ ] Clicking the "Zoom to fit" button should show the entire map fitting in the SVG
- [ ] Clicking the "Reset zoom" button should reset the map to the original zoom level and pan back to the item it panned to after loading the page
- [ ] The "Download timeline" button should create a SVG file that will be downloaded and can be opened after downloading
- [ ] The "More information" button should show a modal with more information on how the familytree works
- [ ] When no item is selected, an explanation is shown on the right side of the page
- [ ] When the vertical size of the screen gets to small (> 576 px), an layover is shown where the familytree can't be used to due to screen/window not being wide enough

#### Worldmap
- [ ] The Google API Maps should properly load
- [ ] For every location, a location marker should be placed on the worldmap
- [ ] Depending on the zoom level, when multiple locations are near together, they are grouped into a marker clusterer
- [ ] Clicking a marker clusterer should zoom in until at least one marker is seperately visible
- [ ] Clicking a marker should show a popup
- [ ] Clicking the link in the popup from the marker, should go to the page of the corresponding item
- [ ] Just like in the detail pages, all website sources for notes in the popups should be clickable links and go to the corresponding website
- [ ] Clicking an item from the sidebar pans the worldmap to that item, zooms in on it and shows the popup for that item
- [ ] The "More information" button should show a modal with more information on how the worldmap works
- [ ] When the vertical size of the screen gets to small (> 576 px), an layover is shown where the familytree can't be used to due to screen/window not being wide enough

### About-us:
There are no interactable elements on this page

### Contact-us:
- [ ] Sending a message using the contact form, should send the message from EMAIL_USER to EMAIL_TO
- [ ] The email should contain any emoji's and special characters entered using the form

### Login:
- [ ] Clicking "Log in" without username or password should show an error for both fields
- [ ] Trying to log in with invalid credentials should show an error 
- [ ] Trying to log in with valid credentials should log you in and redirect you to the settings page
- [ ] Trying to go to the settings page without being logged in, should redirect you to the login page

### Settings:
- [ ] Refreshing the settings page should not log you out or redirect you to the login page
- [ ] Emoji's, special characters and styling should be propperly saved after adding or editing a blog
- [ ] The date and time on every blog should correctly correspond to the moment a blog has been added
- [ ] Adding, editing and deleting a blog should update the blog table accordingly
- [ ] The log-out button should properly log you out
- [ ] Going to the log-in page while aready be logged in, should redirect you to the settings

### API
- [ ] Go to http://localhost/api/blogs/all and http://localhost/api/blogs/1 and check the data received (should respectively be a list of all the blogs and the data of the first blog)
- [ ] Go to http://localhost/api/books/all and http://localhost/api/books/1 and check the data received (should respectively be a list of all the books and the data of the first book)
- [ ] Go to http://localhost/api/events/all and http://localhost/api/events/1 and check the data received (should respectively be a list of all the events and the data of the first event)
- [ ] Go to http://localhost/api/peoples/all and http://localhost/api/peoples/1 and check the data received (should respectively be a list of all the peoples and the data of the first person)
- [ ] Go to http://localhost/api/peoples/15/maps and check the data received (should be a list of all the maps this person is in)
- [ ] Go to http://localhost/api/locations/all and http://localhost/api/locations/1 and check the data received (should respectively be a list of all the locations and the data of the first location)
- [ ] Go to http://localhost/api/specials/all and http://localhost/api/specials/1 and check the data received (should respectively be a list of all the specials and the data of the first special)
- [ ] Go to http://localhost/api/timeline/all and http://localhost/api/timeline/1 and check the data received (should respectively be a list of all the timelines and the data of the first timeline)
- [ ] Go to http://localhost/api/familytree/all and http://localhost/api/familytree/1 and check the data received (should respectively be a list of all the familytrees and the data of the first familytree)
- [ ] Go to http://localhost/api/worldmap/all and check the data received (should be a list of all the locations with known coordinates)

## Current progress
The current version of the website checks all of the boxes, but still has some small bugs. These bugs are stored as "Issues" in this repository and can be found [here](https://github.com/Zowiezo101/TheProDeoProject/issues).

## Future plans
- As of now, localisation is done using both JSON and PHP files for each available language. It's much easier to maintain these using JSON files
- Implement some sort of login service so people can use their own API keys when the global API keys have been used up for the month
- Automatically disable the API when the global API keys have been used up for the month
- Make the website more mobile-friendly and friendly for all browsers in general