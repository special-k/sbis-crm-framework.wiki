```
define('js!SBIS3.CRM.Contact',
   [
      'js!SBIS3.CRM.CompoundControl'
      // ...
   ],
   function(CompoundControl, dotTplFn, handlers, EmployeeModule) {

   var moduleClass = CompoundControl.extend({
      // ...

      init: function() {
         moduleClass.superclass.init.call(this);
         var
            self = this,
            button = self.getChildControlByName('button'),
            browser = self.getChildControlByName('browser');
            // ...

         self._button = button;
         self._browser = browser;

         self.subscribeTo(button, 'onActivated', function() {
            this.sendCommand('save');
         });
         browser.subscribe('onBeforeLoad', self.beforeLoad.bind(self));
      },

      getButton: function() {
         return this._button;
      },

      beforeLoad: function(eventObject) {
         this._someActionOnLoad();
         // ...
      },

      _someActionOnLoad: function() {
         // ...
      }

   });

   return moduleClass;
});
```