
If you want to get a selected value from a **Option** just use the value key word of the **Select** control

## HTML
```html
<select class="form-control" id="gender">    
    <option value="M">Male</option>  
    <option value="F">Female</option>  
</select>
```
		
## jQuery

```javascript
<script>
    console.log($('#gender').val());  

    $("#gender").on('change', function (e) {  
        console.log(this.value);`  
    });
</script> 
``` 