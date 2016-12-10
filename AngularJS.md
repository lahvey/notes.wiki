### Issues
* [A way to detect if Angular finished rendering of HTML DOM](https://github.com/angular/angular.js/issues/734)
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
* {{ variable }} double curly braces do not work

If swig template is used, it should be conflict. Use ngBind or ngValue instead, or change swig tag.

### $scope.$watch
[![The Three Watch Depths of AngularJS](http://teropa.info/images/angular_watch_depths.png)](http://teropa.info/blog/2014/01/26/the-three-watch-depths-of-angularjs.html)

### UI Router
* [ui-router debug](http://stackoverflow.com/questions/20745761/what-is-the-angular-ui-router-lifecycle-for-debugging-silent-errors/20786262#20786262) - [debug in console](https://gist.github.com/stevermeister/aab6dcceff81b1449855)
* [bind array to checkbox](http://stackoverflow.com/questions/14514461/how-can-angularjs-bind-to-list-of-checkbox-values)

### UI Bootstrap 
* ui-pagination always set to 1 when using ui-router, this is because total is set to 0 before http fetch is resolved, so should set page after the total is set.
```js
Resource.query($stateParams, function(resources, headers) {
  $scope.resources = resources;
  $scope.total = headers('Total');
  $scope.page = $stateParams.page || 1;
});
```