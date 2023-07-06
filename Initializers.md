#### Initializer is public constructor that is applied before any other constructor
```cs
class SomeClass(Int32 someInt)

Int32 _someInt = someInt // You can use initializer arguments
                         // to inititalize fields

public this():
  // ...
;

public this(String someString):
  // ...
;
```
> This is very handy when you have things like Dependency Injection

Public API of SomeClass from this example will be
1. `SomeClass(Int32 someInt)`
2. `SomeClass(Int32 someInt, String someString)`

#### Initializers can be combined with base class field intialization, [see](https://github.com/qt-kaneko/AFSharp/wiki/Fields#you-can-set-base-class-fields-using-)
```cs
class SomeClass(Int32 someInt) : SomeBaseClass

SomeBaseField = someInt
```