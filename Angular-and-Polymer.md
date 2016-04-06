source: http://blog.sethladd.com/2014/02/angular-and-polymer-data-binding.html

# Angular and Polymer

I get asked "Should I use Angular or Polymer?" a lot. My answer is, "Yes". That is, both libraries have distinct strengths, and you can use both in the same app.

Polymer excels at creating encapsulated custom elements. You can use those custom elements in any web app or web page, regardless if that app is built with Angular, Ember, etc. Angular excels at application engineering, with dependency injection, end-to-end testability, routing, and services.

![img](https://github.com/lukechi1219/dartlang-tw/blob/master/images/Angular_Polymer.png)

Here are some features that Angular offers:

* directives - kind of like mixins or traits for DOM nodes
* dependency injection
* testing support
* routing
* services
* server communication

Here are some features that Polymer offers:

* \<polymer-element\> - convenient way to declare custom elements
* widgets
* polyfills for new web platform features
* encapsulation for the DOM
* built on emerging web standards

There are some similar features between the two libraries. Both libraries implement a data binding solution (which we cover below). Angular is beginning to build on top of emerging web standards (like Shadow DOM). I expect that, over time, more and more of Angular will take advantage of the Web Components family of specifications.