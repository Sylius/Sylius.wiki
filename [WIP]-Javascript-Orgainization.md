# Jquery plugin template
`
!function($){
    "use strict"

    var Constructor = function (element) {}

    Constructor.prototype = {
        constructor : Constructor,
        function: function(){},
        //...
    }

    /*
     * Plugin definition
     * pluginName match the name of the plugin.
     */
    $.fn.Constructor = function (options) {
        return this.each(function () {
            var $this = $(this);
            var data = $this.data('pluginName');
            var options = typeof option == 'object' && option;

            if (!data) {
                $this.data(
                    'pluginName',
                    (data = new Constructor(this, options))
                )
            }
        })
    }

    $.fn.Constructor.Constructor = Constructor;
}(jQuery);
`
# 