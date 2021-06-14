ErrantErrands utilizes Google Maps and Google Direction APIs to provide users with optimized routes for completion of a variety of location based tasks. 

The application will feature a user friendly interface that allows users to add new errands, favorite previously used tasks and routes, and calculate routes using Google Map view directly within the application. 

Technical challenges:

Collecting all url's of open tabs in all open windows and storing in our database Collecting other information (e.g., time and date tab opened) from the objects returned by API methods Handling changes to the structure of the tree when a user moves or closes a tab. The chrome.tabs API has methods that can listen for such moves. Testing the window type before putting a url in the database. The default setting should be to ignore popups; a user may be able to change this setting.

##### [](https://github.com/Kyle01/rabbit_hole_rescue/blob/master/misc_docs/README.md#backend-mongodbexpress-1)Backend: MongoDB/Express

The browser data will be stored as nodes in a tree structure. Each node object will contain the following properties:

time accessed URL parent_node array of children nodes base_domain_name webpage_label note (string for description)

The trees will belong to tabs, which will belong to windows, which will belong to a date.

Technical challenges:

Connecting the Chrome extension's data collection to the MongoDB database

##### [](https://github.com/Kyle01/rabbit_hole_rescue/blob/master/misc_docs/README.md#frontend-reactnodejs)Frontend: React/Node.js

The data will be visualized in a Web application using the D3 library. The visualization will take the form of linked circles. The Web app will also provide search capability

Technical challenges:

-   Reading data from MongoDB database and organizing for display
-   Constructing visualization using D3
-   Fetching data to build a popup for each node
-   Implementing effective search

[](https://github.com/Kyle01/rabbit_hole_rescue/blob/master/misc_docs/README.md#accomplished-over-the-weekend)Accomplished over the Weekend
-------------------------------------------------------------------------------------------------------------------------------------------

-   All members of the team read the Chrome and MERN tutorials
-   Set up database
-   Wrote proposal Readme and planned work for the week
-   Implement user authorization on database backend - Kyle and Nick (completed on Sunday)

[](https://github.com/Kyle01/rabbit_hole_rescue/blob/master/misc_docs/README.md#group-members--work-breakdown)
--------------------------------------------------------------------------------------------------------------