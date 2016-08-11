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