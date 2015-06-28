### Issues
* ngOptions does not select promise resolved value
http://stackoverflow.com/questions/28805379/ng-options-not-selecting-last-item-in-option-array
```html
<select name="type" data-ng-model="type" id="type" class="form-control" ng-options="type for type in types"></select>{{type}}
```
```js
$scope.types = ['a', 'b'];
$timeout(function(){
  $scope.type = 'b';
}, 0);
```
Solution: set initial default value for the model.
```js
$scope.type = 'a';
```