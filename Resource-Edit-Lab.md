The Resource Edit lab experiments with an HTML and mobile first take on the MODX 2.x Resource Edit page. Thus far, the lab has been written HTML first and progressively enhanced with React + Redux. It would be great to enhance it with other frameworks, or "drivers" such as AngularJS as well.

The React + Redux proof can be accessed at:  
http://jpdevries.github.io/matboard/labs/resource-edit/

Notice as you interact with the form the console logs the current state of the store.

### Screenshot
![](http://j4p.us/1z2K2q2x171F/Screen%20Shot%202016-05-21%20at%202.33.34%20PM.png)
![](http://j4p.us/3k1n011f090s/Screen%20Shot%202016-05-21%20at%202.47.00%20PM.png)

### Screencasts
 - [Matboard + Redux MODX Resource Edit Concept ](https://vimeo.com/167354210)
 - [Matboard Edit Form Code Explanation](https://vimeo.com/167357747)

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

### To dos
 - [ ] Internationalization
 - [ ] Tests
 - [ ] a11y audit

### Design Patterns
- Mirrored Calls to Action

### Up for Consideration
 - [ ] AngularJS Driver?
 - [ ] VanillaJS Driver?

### Notes
This was my first time using Redux and I love it. It took some time to understand the fundamental concepts of using a store with reducers and actions but once it clicks, a new super power is unlocked. React + Redux allows us to hook our views up to the database with two&ndash;way data binding while maintaining complete creative freedom over our views. 

Currently there is some duplication with the markup being in `index.html` as HTML first as well as in the React JSX. If powered by a Node backend `index.html` could be authored using those same React components. 