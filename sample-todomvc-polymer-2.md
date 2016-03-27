Page Description

***
in ***td_item.dart***

`````
@HtmlImport('td_item.html')
library todomvc.td_item;
`````

ref: https://github.com/dart-lang/polymer-dart/wiki/dart-to-html-imports

We propose adding an @HtmlImport annotation that indicates that Dart is interested in loading HTML code. <br/>
During development time, the annotation behaves as a static initializer that dynamically injects the HTML import to the page. <br/>
For deployment, a transformer will be used to eliminate the dynamic injection of HTML imports and replace them with actual inlined HTML code.

***

`````
@PolymerRegister('todo-item', extendsTag: 'li')
class TodoItem extends LIElement with PolymerMixin, PolymerBase, JsProxy {
`````

**LIElement (is not LiElemtnt)**

**JsProxy**

`````
/// Mixin this class to get js proxy support! If a [JsProxy] is passed to [convertToJs] then you will get back a
/// [JsObject] which is fully usable from JS, but proxies all method calls and properties to the dart instance.
/// Calling [convertToDart] on that [JsObject] will also return the original dart instance (not a copy).
`````

***

ref: https://github.com/dart-lang/polymer-dart/wiki/properties

declare properties on your custom element by adding the @property annotation to any public field of the class. This allows a user to configure the property from markup (see attribute deserialization for details). Any property that's part of your element's public API should be annotated with @property.

`````
  @property
  bool editing = false;
`````

@property /// default is (reflectToAttribute: true) ??

`````
  @Property(reflectToAttribute: true)
  bool isHappy;
`````

reflectToAttribute <br/>
Set to true to cause the corresponding attribute to be set on the host node when the property value changes. If the property type is bool, the attribute is created as a standard HTML boolean attribute (set if true, not set if false) 

`````
  // Need to notify parent when we modify the item, since whether its completed
  // or not affects its visibility based on the current filter.
  @Property(notify: true)
  Todo item;
`````

@Property(notify: true) /// If true, the property is available for two-way data binding. 

`````
  @Property(computed: 'getClassString(editing, item.completed)')
  String classString;
`````

@Property(computed: '...') /// The value is interpreted as a method name and argument list.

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

`````
  @reflectable
  editAction([_, __]) {
    set('editing', true);
    // schedule focus for the end of microtask, when the input will be visible
    new Future(() {}).then((_) {
      $['edit'].focus();
    });
  }
`````

@reflectable

Dart note: You can annotate methods with @reflectable in order to make them available via reflection.

ref: <br/>
https://pub.dartlang.org/packages/reflectable <br/>
http://stackoverflow.com/questions/33113659/what-is-the-purpose-of-reflectable-in-polymer-dart-1-0-0 <br/>

without the @reflectable annotation the tree shaker will throw away all the meta data needed by polymer. Polymer uses https://pub.dartlang.org/packages/reflectable to allow it to use a limited amount of reflection without bloating the code size too much.

you need to annotate every method with @reflectable that you want expose to Polymer to be used as event handler (on-tap="clickHandler") or for bindings with funciton calls like attribute-name="{{computeValue(someName)}}". You also need to annotate every field in a model class you want to bind to

`````
Person extends JsProxy {
  @reflectable String firstName;
  @reflectable String lastName;
}
`````

