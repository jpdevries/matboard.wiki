The User Edit lab experiments with an HTMl and mobile first take on the MODX 2.x User Edit page. Thus far, the lab has been written HTML&ndash;first and progressively enhanced with React + Redux. It would be great to enhance it with other frameworks, or "drivers" such as AngularJS as well.

Notice the Create New User Setting and Add User to User Group components support synchronous `.no-js` users as well.

The React + Redux proof can be accessed at:  
http://jpdevries.github.io/matboard/labs/user-edit/

Notice as you interact with the form the console logs the current state of the store.

### Features
 - Accessible
 - Responsive
 - Keyboard Friendly
 - Lightweight (CSS + JS is less than 16kb over GZIP excluding CDN requests)
 - HTML&ndash;first
 - React + Redux 0.15
 - Two Way Data Binding
 - Supports hCard microformat
 - Politically Correct Gender Options

### Front End Dependencies
 - React
 - ReactDOM
 - Redux
 - React Redux

### To dos
- [ ] Update User Setting (after create)
- [ ] Internationalization
- [ ] Tests
- [ ] a11y audit

### Design Patterns
- Async Collapse
- Nodal

### Up for Consideration
 - [ ] AngularJS Driver?
 - [ ] VanillaJS Driver?

### Notes
React + Redux allows us to hook our views up to the database with two&ndash;way data binding while maintaining complete creative freedom over our views. 

Currently there is some duplication with the markup being in `index.html` as HTML first as well as in the React JSX. If powered by a Node backend `index.html` could be authored using those same React components. 

### Screenshots
![](http://j4p.us/0Z0O1E2z2Y0o/Screen%20Shot%202016-05-23%20at%202.06.37%20PM.png)
![](http://j4p.us/3L113b1A3N2f/Screen%20Shot%202016-05-23%20at%202.11.57%20PM.png)

### Screencasts
WIP