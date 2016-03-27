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

ref: <br/>
 http://blog.sethladd.com/2013/03/first-look-at-dart-mixins.html <br/>
 https://www.dartlang.org/articles/mixins/ <br/>

You can use mixins to help inject behavior into your classes without using inheritance. Use a mixin when you have shared functionality that doesn't fit well in a is-a relationship.

Restrictions on mixin definitions include:
 1. Must not declare a constructor
 1. Superclass is Object
 1. Contains no calls to super

Mixin 实质上是利用语言特性（比如 Ruby 的 include 语法、Python 的多重继承）来更简洁地实现组合模式。<br/>
ref: https://www.zhihu.com/question/20778853

Dart considers a mixin as the delta between a subclass and its superclass. That is, every time you define an is-a relationship with the extends keyword, you are really defining a delta between the new class and its parent class. In other words, a subclass definition is like a mixin definition.

Given that short description, it should come as no surprise that an abstract class (with a few restrictions) is itself a mixin. Here is an example of a Persistance mixin:

`````
 abstract class Persistence {  
  void save(String filename) {  
   print('saving the object as ${toJson()}');  
  }      
  void load(String filename) {  
   print('loading from $filename');  
  }  
  Object toJson();  
 }  
`````

`````
 abstract class Warrior extends Object with Persistence {  
  fight(Warrior other) {  
   // ...  
  }  
 }  
   
 class Ninja extends Warrior {  
  Map toJson() {  
   return {'throwing_stars': true};  
  }  
 }  
   
 class Zombie extends Warrior {  
  Map toJson() {  
   return {'eats_brains': true};  
  }  
 } 
`````

`````
 main() {  
  var ninja = new Ninja();  
  ninja.save('warriors.txt');  
    
  var zombie = new Zombie();  
  zombie.save('warriors.txt');  
 } 
`````


***

PolymerMixin: define polymerCreated()

`````
/// Basic api for re-using the polymer js prototypes.
@jsProxyReflectable
abstract class PolymerMixin implements CustomElementProxyMixin {
  JsObject _proxy;

  JsObject get jsElement {
    if (_proxy == null) {
      _proxy = new JsObject.fromBrowserObject(this);
    }
    return _proxy;
  }

  void polymerCreated() {
    jsElement.callMethod('originalPolymerCreatedCallback');
  }
}
`````

***

PolymerBase: A mixin to make it easier to interoperate with Polymer JS elements.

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

[sample todomvc polymer 2](sample-todomvc-polymer-2)
