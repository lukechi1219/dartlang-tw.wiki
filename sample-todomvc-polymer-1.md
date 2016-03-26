Page Description

***
import all .dart files here -> sample-todomvc-polymer / web / ___index.dart___

***
If the element extends a native HTML element, then you must use two arguments: 

* the HTML element name, 
* and the custom element name.

For example, the following has the same effect as ***\<button is="fancy-button">\</button>***:<br/>
Element b = new Element.tag('button', 'fancy-button');<br/>

ref: https://github.com/dart-lang/polymer-dart/wiki/registration-and-lifecycle#extend-native-html-elements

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

What is Mixin?

ref: http://blog.sethladd.com/2013/03/first-look-at-dart-mixins.html

***

PolymerMixin

***

PolymerBase 

***

`````
  TodoInput.created() : super.created() {
    polymerCreated();
  }
`````

polymerCreated();

ref: http://blog.butlermatt.me/2013/10/new-dart-and-polymer-update-0-8-5-1_r28990/

One of the important things to now note is that Polymer Elements are now legitimate HTML elements. As such one update that is required is to change your constructors for your elements. All custom elements require the created() constructor. See the breaking change announcement. So to start with, just PolymerElements will look like this:

`````
@CustomTag('my-element')
class MyElement extends PolymerElement {
  MyElement.created() : super.created();
}
`````

If you are extending an element in your markup, for instance: <polymer-element name="my-element" extends="div"> Then your Dart class must match, and must include a call to polymerCreated() in the created constructor:

`````
@CustomTag('my-element')
class MyElement extends DivElement with Polymer, Observable {
  MyElement.created() : super.created() {
    polymerCreated();
  }
}
`````

***

To Be Continued...