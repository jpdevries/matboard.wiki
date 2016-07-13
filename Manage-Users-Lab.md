The Manage Users demo can be accessed at:  
http://jpdevries.github.io/matboard/labs/manage-users/

The Manage Users Lab experiments with an HTML and mobile first concept for page to create, quick create, edit, duplicate, delete, and email users. There is a Quick Create form which is initially hidden behind a button for `.js` users followed by search and filter components. Below the search area is a User Group component for each group of users. One user can belong to one or more user groups. Updating a single user object in the Redux store will reflect the change in the one or more user groups that user belongs to.

The User Group component follows the pattern explored in the [Settings Table Lab](https://github.com/jpdevries/matboard/wiki/Settings-Table-Lab). The User Group Component is actually a simple HTML `<table>`. Each user consists of a row that displays the username and status followed by a row which contains a form to quick edit / edit, duplicate, delete, email, or save the user. Similar to the settings table, these "hidden forms" are initially accessible for `.no-js` users.

### Screenshots
![](http://j4p.us/020t1F1y3F1N/Screen%20Shot%202016-05-31%20at%2011.29.56%20AM.png)  
![](http://j4p.us/0M3F1c1r0F0K/Screen%20Shot%202016-05-31%20at%2011.30.43%20AM.png)

## Bulk Actions
Bulk Actions such as activate, suspend, delete, and email can be performed on multiple members of a group. JavaScript users can asynchronously choose users to perform bulk actions on. `.no-js` users will only be able to perform the on the entire&nbsp;group.  

![](http://j4p.us/0N2D0N0b132C/email_mgab.gif)  

### Screencasts
 - [Manage Users Concept](https://vimeo.com/168413717)

### Features
 - Accessible
 - Lightweight (CSS + JS is less than 8kb over GZIP excluding CDN requests)
 - HTML&ndash;first
 - React + Redux 0.15
 - Two Way Data Binding

### Front End Dependencies
 - React
 - ReactDOM
 - Redux
 - React Redux


### Design Patterns
 - Mirrored Calls to Action
 - Async Collapse
 - Focus Show
 - Flexible Items