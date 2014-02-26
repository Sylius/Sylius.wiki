## Best practice
```javascript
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
