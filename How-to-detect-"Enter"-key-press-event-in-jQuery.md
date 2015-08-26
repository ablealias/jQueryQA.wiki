If you want to detect your enter key press, we can use jQuery, see the sample code below,

## HTML

````html
  <body>
    <p> Press enter key in Text box</p>
    <input type="text" id="txt"/>
  </body>
````

##jQuery
````javascript
$(document).ready(function(){
  
  $('#txt').keydown(function (e){
      if(e.keyCode == 13){
          alert('you pressed enter ^_^');
      }
  })  
});
````
[Plunker Link](http://plnkr.co/edit/Vgx0vu)