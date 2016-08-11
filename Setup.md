Welcome to the Angular tutorial wiki!

Why Node.js ? 

When working on a JavaScript based web application, chances are you end up with a pile of JavaScript files that would end up in your HTML file like so:

```javascript
    <script src="/js/lodash.js"></script>
    <script src="/js/jquery.min.js"></script>
    <script src="/js/dependency2.js"></script>
    <script src="/js/dependency1.js"></script>
    <script src="/js/main.js"></script>
    ...
```

Can be replaced with 

```javascript
var $ = require('jquery')
function greet() {
	$('h1').html('Hello World')
}
module.exports = greet
```

However this will not work per se. That’s because the browser doesn’t understand Node modules therefore it doesn’t know how to require other JS files. Luckily there is a very useful tool called Browserify which solves this problem.

Browserify

Browserify is a Node module that takes your main JavaScript file, read all its required dependencies (and dependencies of dependencies), and spits out a single JavaScript file, ready to be included in your HTML. This file contains JavaScript code that is actually compatible with browsers, in other words, it browserfies your Node modules. You might think that using a plugin to concatenate JS files together would do the same job, but it won’t. That’s because when concatenating source files you will have to take into consideration their order based on the logic behind each file. The order in which you concatenate your source files is crucial because it potentially affects their execution. What if, for instance, a file is needed after and before another file? Browserify will take care of that.

Gulp

Gulp is a versatile tool that automates your workflows. It can do things like compiling your sass files, optimizing assets, compile CoffeeScript and browserifying your Node modules. There is a gulp plugin for virtually every task you’d need to automate in your development workflow. It also has nifty options like executing specific tasks when a file is saved in your project. For example, you can set it to watch a .sass file, so that whenever you save it, Gulp executes a task that compiles that sass file and saves it to your /public/css directory.

Let’s start
Now that we have an idea about the tools we’re going to use, let’s create an Angular based app from scratch.

Install Node


[https://nodejs.org/en/](https://nodejs.org/en/)

```javascript
node -v
```
Create a project

Now we will make an empty directory and create a package.json file

```javascript
mkdir tutorial && cd tutorial 
npm init
```
If you are familiar with Node, npm init will fire a command line utility that will ask some information about your new app, like its name, version, license type, etc. Once done, it creates a package.json file in the root of the project directory, with all the details included. This file will also include a list of all the dependencies you will use in this project—either devDependencies, which are the ones your project will need for the development process, or/and dependencies, which are the ones needed by the the app to run, like jQuery or lodash for example.

For now, let’s leave the package file as is, then

Install Gulp
Open Terminal and install the Gulp package

```javascript
npm install gulp --save-dev
```

After you install Gulp, you will find a new directory in your project called node_modules. This holds the source code of your installed packages. Of course, if you’re going to version control your app, you should add this folder to .gitignore, because you don’t want to push it to your repo (as this folder will be very big in file size). Then, whoever will clone your app can just run npm install, which will install every dependency in your package.json file and create a brand new node_packages folder for that specific working directory.

Install some Gulp plugins
Now let’s go ahead and install some Gulp plugins. We will start with gulp-connect which simply fires a static, localhost server that serves your app statically, since this is a front-end project anyways.

```javascript
npm install gulp-connect --save-dev
npm install gulp-ruby-sass --save-dev
```

Create your first Gulp task
Now let’s create a gulpfile.js in the root of our project directory and write the following JS code:

```javascript
var gulp = require('gulp')
var sass = require('gulp-ruby-sass')
var connect = require('gulp-connect')

gulp.task('connect', function () {
	connect.server({
		root: 'public',
		port: 4000
	})
})
```
Now let’s try if it works. Go ahead an create a public folder in the root of your project, then create an index.html file in it:

```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>My App</title>
</head>
<body>
	<h1>It works!</h1>
</body>
</html>
```
```javascript
gulp connect
```

Now that we have our basic local server setup, lets write some Angular code.

Let’s start by adding an app/main.js file in the root directory of your project (inside an app directory)


```javascript
require('angular')

var app = angular.module('app', [])

app.controller('MainController', function($scope) {
	$scope.message = 'Angular Works!'
})
```
Install and create a Browserify task
A few weeks ago, there was a Gulp plugin called gulp-browserify which used to do the job. Now it’s deprecated as it was considered redundant by Gulp. That’s because the Browserify module itself can be used alone in a Gulp task. Let’s see how.

First install Browserify and vinyl-source-stream, which is a package that converts a Browserify stream into a stream that Gulp actually understands.

```javascript
npm install --save-dev browserify vinyl-source-stream 
```
Then require both of them in your gulpfile.js, which should look like this:

```javascript
var gulp = require('gulp')
var sass = require('gulp-ruby-sass')
var connect = require('gulp-connect')
// requires browserify and vinyl-source-stream
var browserify = require('browserify')
var source = require('vinyl-source-stream')

// Connect task
gulp.task('connect', function () {
	connect.server({
		root: 'public',
		port: 4000
	})
})
```

Now, it’s important to know that generally, most of your Gulp tasks will essentially do three things:

1 - It grabs one or many files

2 - It manipulates them

3 - Saves them somewhere

Obviously an exception has been made for the connect task which didn’t really manipulate any file so far. But that’s a rarity.

Now let’s write a task that does the above three things: takes your app/app.js file, browserifies it and saves it to public/js/main.js to be then included in your HTML file.

Append this code to your gulpfile.js:
```javascript
gulp.task('browserify', function() {
	// Grabs the app.js file
    return browserify('./app/app.js')
    	// bundles it and creates a file called main.js
        .bundle()
        .pipe(source('main.js'))
        // saves it the public/js/ directory
        .pipe(gulp.dest('./public/js/'));
})
```

That’s it. Now before running this task we have to actually install the angular Node package, because we are including it in the first line of our app.js file. That’s cool because this way, all you need to do is:

```javascript
npm install --save angular
```
Now that you have angular installed as a dependency (note the --save option this time) we can go ahead and edit our public/index.html file to load our app.js file. Also we will need to refactor this file to have an ng-app="app" attribute and a controller that shows a message. Your index.html file should look like this:

```
<!DOCTYPE html>
<html lang="en" ng-app="app">
<head>
	<meta charset="UTF-8">
	<title>My App</title>
	<script src="/js/main.js"></script>
</head>
<body>
	<div ng-controller="MainController">
		<h1></h1>
	</div>
</body>
</html>
```

Now that our tasks are ready and the Angular dependency are installed, we can go ahead and run the browserify task:
```javascript
gulp browserify
gulp connect
```

Gulp will log how long it took to do the task. When it’s done, you should find a main.js file inside of public/js.

Now add <h1>{{message}}</h1> 

to index.html

```
<!DOCTYPE html>
<html lang="en" ng-app="app">
<head>
	<meta charset="UTF-8">
	<title>My App</title>
	<script src="js/main.js"></script>
</head>
<body>
<div ng-controller="MainController">
	<h1>{{message}}</h1>
</div>
</body>
</html>
```

Developers are lazy by nature and running tasks manually whenever we make a change to our JS files is less than productive. So let’s add a function that fires the browserify task whenever a JS file is saved.

Append this to your gulpfile.js:

```javascript
gulp.task('watch', function() {
	gulp.watch('app/**/*.js', ['browserify'])
})

gulp.task('default', ['connect', 'watch'])
```

We’ve added two new tasks. The first one is a watch task which tells Gulp to watch every .js file in any subdirectory inside /app. Whenever a file is saved, the browserify task will run. To be more specific the gulp.watch() method takes two arguments. The first is a string with a file pattern, the second is an array of tasks to perform.

The last task, default is a shortcut task. This tells Gulp that if we just run gulp in terminal, it should run the connect task—therefore start our localhost server—and run the watch task which will watch our files and eventually run their associated tasks. 

Now on terminal:
```javascript
gulp
```
Add Live reload 
```javascript
npm install --save-dev gulp-livereload
```
```javascript
var gulp = require('gulp');
var sass = require('gulp-ruby-sass');
var connect = require('gulp-connect');
// requires browserify and vinyl-source-stream
var browserify = require('browserify');
var source = require('vinyl-source-stream');
livereload = require('gulp-livereload');

gulp.task('connect', function () {
    connect.server({
        root: 'public',
        port: 4000
    })
});

gulp.task('browserify', function() {
    // Grabs the app.js file
    return browserify('./app/app.js')
    // bundles it and creates a file called main.js
        .bundle()
        .pipe(source('main.js'))
        // saves it the public/js/ directory
        .pipe(gulp.dest('./public/js/'));
});

gulp.task('watch', function() {
    livereload.listen();
    gulp.watch('app/**/*.js', ['browserify'])
});

gulp.task('default', ['connect', 'watch']);

```

Modular Angular
Now that we have set up our basic Gulp tasks, let’s take advantage of Node and Browserify and split our code. For example, a good thing to do at this point would be to split our MainController controller from the actual app.js file. Let’s do that.

First create a controllers folder in the app directory. The create a MainController.js file in there which should look like this:

```javascript
module.exports = function($scope) {
	$scope.message = 'Message!'
}
```

Compile sass with Gulp
We have already installed our gulp-ruby-sass plugin so let’s use it. First let’s create a sass directory in the root of our project and then stick a sass file into it, like style.sass. Note that this would work with .scss files as well, but I like .sass better because it’s less cluttered.

```
$someColor: #bada55
h1
	color: $someColor
```
Then write a Gulp task:

```javascript
gulp.task('sass', function() {
	return sass('sass/style.sass')
		.pipe(gulp.dest('public/css'))
})
```
And edit the watch task so that it watches the sass file as well:

```javascript
gulp.task('watch', function() {
	gulp.watch('app/**/*.js', ['browserify'])
	// Watches for changes in style.sass and runs the sass task
	gulp.watch('sass/style.sass', ['sass'])
})
```

Now all you need to do is to actually link the style.css file that will be generated, into the <head> of the HTML file:
```
<link rel="stylesheet" href="/css/style.css">
```
Now run gulp in terminal, make changes to your .sass file and observe.


