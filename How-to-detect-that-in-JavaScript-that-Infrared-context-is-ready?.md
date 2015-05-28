When Infrared context is ready library sends Event with name "ir_load" into JavaScript.

To detect this event add following code:
```js
window.addEventListener('ir_load', function (){
    // Add your code here
});
```