source: http://blog.sethladd.com/2011/11/variables-and-optional-types-in-dart.html

Dart: structured web programming lang, complete libraries, vm, editor. Designed to help create complex & feature rich apps for modern web.

`// A common pattern is to make static variables final,`

`// usually to declare enumerations or human readable names for codes.`

`class States {`
    `static final ON = 1;`
    `static final OFF = 0;`
`}`

`main() {`
    `final msg = hello;`
    `print(msg);`
    `msg = world;  // ERROR: cannot assign value to final variable`

    `print(States.ON);`
`}`


Privacy

Dart has two levels of privacy for its variables: **public** and **private to its library**. We will cover how private works when we introduce libraries in another blog post. For now, everything you see is public.

You might see variables with names prefixed with underscore like _foo. The underscore marks the variable as private to the library it was declared in. More on this soon.

Dart supports optional typing, and treats type declarationss basically like annotations for tools and documentation.

What's important to remember is that if you write code that can run, it will run, even if the type declarations aren't correct.

Dart is a fan of optional types because they reduce programmer friction. 

`main() {`
    `print(4 is String);        // false`
    `print("hello" is String);  // true`
    `print(4 is Dynamic);       // true`
    `print(4 is num);           // true`

    `var x = 1;`
    `print(x is Dynamic);       // true`
    `print(x is num);           // true`
`}`

The **is** check is not affected by the declared types, instead it is checking what the type of the variable actually is.

Dart Built-in Types

Dart provides Object as the super type. You'll also find:

* Dynamic (used when no static type is provided)
* String
* bool
* num
 * int
 * double
* Collection
 * List
 * Set
* Map
* others...

