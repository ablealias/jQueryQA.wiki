If you want to sort html table's multiple column values while user click on the table header title, we can use the **orderBy** filter service. For example, I have the following table header in html

````html
<thead>
	<tr>
		<th ng-click="sort('-TAG',reverse=!reverse)" style="cursor: pointer; cursor: hand;">Tag </th>
		<th ng-click="sort('-DocName',reverse=!reverse)" style="cursor: pointer; cursor: hand;">Document Name</th>
		<th>Time(H:M:S)</th>
		<th>Number of Pages</th>
		<th ng-click="sort('-OrderDate',reverse=!reverse)" style="cursor: pointer; cursor: hand;">Upload Date</th>	  
	</tr>
</thead>
````
So, we need to create a user defined angular function called **sort**, that function needs to call in each table header's **ng-click** event with param column name and asc or desc (boolean value). Here is the angular function,

````javascript
$scope.sort = function(field,reverse){						
    $scope.orders = orderBy($scope.orders, field, reverse);
};
````
in the above function, **$scope.orders** is my array list which stores the **JSON** array data
 
to use **$filter** service, we have to include the service while declare the Controller function like below,
````javascript
app.controller('CtrlOrder', function($scope,$http,$window,$filter) {

});
````
also we have to a define a variable that needs to store the **orderBy** function, like below,
````javascript
var orderBy = $filter('orderBy');  
````