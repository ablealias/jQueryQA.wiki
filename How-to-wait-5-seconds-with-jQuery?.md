Suppose, if you want to show a DIV for a 5 seconds with a message and fade out it, we can use the **.delay()** method of jQuery. Here is an example, which shows error or success message 

## HTML
````html
<div id="alert-message" class="alert alert-success" style="display:none">
</div>	
````

## jQuery
````javascript
if(data.error){
	$("#alert-message").removeClass("alert alert-success").addClass("alert alert-danger");
	$("#alert-message").html('<strong>Error</strong> <br>'+data.message);						
	$('#alert-message').fadeIn('slow').delay(5000).fadeOut('slow');
}else{						
	$("#alert-message").removeClass("alert alert-danger").addClass("alert alert-success");
	$("#alert-message").html('<strong>Success</strong> <br>'+data.message);						
	$('#alert-message').fadeIn('slow').delay(5000).fadeOut('slow');						
}

````