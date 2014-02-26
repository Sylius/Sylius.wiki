## Best practice
```javascript
### String
Use single quotes '' for strings
```javascript
// bad
var name = "Bob Parr";

// good
var name = 'Bob Parr';
```
### Array
Use the literal syntax for array creation
```javascript
// bad
var items = new Array();

// good
var items = [];
```

If you don't know array length use Array#push.
```javascript
var someStack = [];

// bad
someStack[someStack.length] = 'abracadabra';

// good
someStack.push('abracadabra');
```

When you need to copy an array use Array#slice. jsPerf
```javascript
var len = items.length,
    itemsCopy = [],
    i;

// bad
for (i = 0; i < len; i++) {
  itemsCopy[i] = items[i];
}

// good
itemsCopy = items.slice();
```

### Variables
Use one var declaration for multiple variables and declare each variable on a newline.
```javascript
// bad
var items = getItems();
var goSportsTeam = true;
var dragonball = 'z';

// good
var items = getItems(),
    goSportsTeam = true,
    dragonball = 'z';
```


// Cache your selectors inside of a variable which is BEGIN by a $
var $elem = $("#elem");
```
## Jquery plugin template
```javascript
!function($){
    "use strict"

    var Constructor = function (element) {}

    Constructor.prototype = {
        constructor : Constructor,
        function: function(){},
        //Define all the plugin's methods
    }

    // Plugin definition, pluginName match the plugin's name.
    $.fn.Constructor = function (options) {
        return this.each(function () {
            var $this = $(this),
                data = $this.data('pluginName'),
                options = typeof option == 'object' && option;

            if (!data) {
                $this.data('pluginName', (data = new Constructor($this, options)))
            }
        })
    }

    $.fn.Constructor.Constructor = Constructor;
}(jQuery);
```
