Page Description

***
import all .dart files here -> sample-todomvc-polymer / web / ___index.dart___

***
If the element extends a native HTML element, then you must use two arguments: 

* the HTML element name, 
* and the custom element name.

For example, the following has the same effect as ***\<button is="fancy-button">\</button>***:<br/>
Element b = new Element.tag('button', 'fancy-button');<br/>

`````
@PolymerRegister('td-input', extendsTag: 'input')<br/>
class TodoInput extends InputElement with PolymerMixin, PolymerBase {<br/>
  factory TodoInput() => new Element.tag('input', 'td-input');<br/>
`````

html code

`````
<input is="td-input" id="edit" class="edit" value="{{item.title::input}}" hidden="{{!editing}}">
`````

***

`````
  TodoInput.created() : super.created() {
    polymerCreated();
  }
`````

polymerCreated();

ref: http://blog.butlermatt.me/2013/10/new-dart-and-polymer-update-0-8-5-1_r28990/


...

***
in ***td_item.dart***

`````
@HtmlImport('td_item.html')<br/>
library todomvc.td_item;<br/>
`````

ref: https://github.com/dart-lang/polymer-dart/wiki/dart-to-html-imports

We propose adding an @HtmlImport annotation that indicates that Dart is interested in loading HTML code. <br/>
During development time, the annotation behaves as a static initializer that dynamically injects the HTML import to the page. <br/>
For deployment, a transformer will be used to eliminate the dynamic injection of HTML imports and replace them with actual inlined HTML code.

`````
@PolymerRegister('todo-item', extendsTag: 'li')
class TodoItem extends LIElement with PolymerMixin, PolymerBase, JsProxy {
`````

JsProxy: ...

LIElement (is not LiElemtnt)

`````
  @property
  bool editing = false;
`````

@property

`````
  // Need to notify parent when we modify the item, since whether its completed
  // or not affects its visibility based on the current filter.
  @Property(notify: true)
  Todo item;
`````

@Property(notify: true)

...

`````
  @Property(computed: 'getClassString(editing, item.completed)')
  String classString;
`````

@Property(computed: '...')

...

***

in ***td_item.html*** define \<dom-module name="td-item">

`````
<dom-module name="td-item">
  <link rel="import" type="css" href="td_item.css">
  <template>
    <div class$="{{classString}}" hidden="{{editing}}">
      <input type="checkbox" class="toggle" checked="{{item.completed::change}}" id="completed">
      <label on-dblclick="editAction">{{item.title}}</label>
      <button class="destroy" on-click="destroyAction"></button>
    </div>
    <input is="td-input" id="edit" class="edit" value="{{item.title::input}}" hidden="{{!editing}}">
  </template>
</dom-module>
`````

***

in ***td_todos.html*** 

loop custom tag "td-item" with ***\<template id="todo-repeat" is="dom-repeat" items="{{items}}">***

`````
    <ul id="todo-list">
      <template id="todo-repeat" is="dom-repeat" items="{{items}}">
        <li is="td-item" item="{{item}}"></li>
      </template>
    </ul>
`````

***

To Be Continued...