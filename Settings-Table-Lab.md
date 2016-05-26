The goal of this experiment is to create a settings table that displays a large number of settings while allowing sync and async users alike to create and modify them.

The Settings Table lab experiments with an HTML and mobile first take on the MODX System Settings page. The components and findings could be applied to other pages such as Context Settings or even managing User Groups. 

This proof can be accessed at:  
http://jpdevries.github.io/matboard/labs/settings-table/

Notice as setting rows receive focus a corresponding form appears.

### Features
 - Accessible
 - Supports (`no-js`) via the asynchronous collapse pattern (initially open)
 - Lightweight. Aside from jQuery this experiment is practically weightless
 - Responsive
 - Touch Friendly
 - Keyboard Friendly

### jQuery
When rows receive focus they display a corresponding form below.
```js
$('.settings-table').each(function(){
  $(this).on( 'focusin click', 'tbody > tr:not(.contextual-setting)', function(e) {
    $(this).addClass('open').siblings('.open').removeClass('open');
  });
});
```

### Font End Dependencies
- Modernizr
- jQuery

### Design Patterns
 - Async Collapse
 - Focus Show
 - Flexible Items

### Todos
- [ ] Progressively Enhance
- [ ] remove jQuery dependency (port to VanillaJS)
- [ ] a11y audit

### Notes
While jQuery is used to toggle a `.open` class, this affect can also be achieved solely with pure CSS3. jQuery is used for cross browser compatibility. `.no-js` users will be presented with all `.contextual-setting` forms initially expanded. 

```scss
tbody {
  > tr {
    &.open + .contextual-setting, &:focus + .contextual-setting {
      display:table-row !important; /* display the setting form for open rows */
    }
  }
}
```

### Screencast
- [Accessible Settings Table](https://vimeo.com/167539162)

### Screenshots
![](http://j4p.us/033v1X1h3i1n/Screen%20Shot%202016-05-23%20at%201.34.02%20PM.png)  
![](http://j4p.us/2I37283j0G2k/Screen%20Shot%202016-05-23%20at%201.34.14%20PM.png)
![](http://j4p.us/2p3U0X2N3u2w/Screen%20Shot%202016-05-23%20at%201.42.06%20PM.png)
