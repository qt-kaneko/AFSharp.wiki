#### Property declaration:
```cs
class SomeClass

public Int32 SomeProperty:
  get:
    // ...
  ;
  set:
    // ...
  ;
;

public Int32 SomeAutoProperty: get; set;
public Int32 SomeAutoProperty2:
  get;
  set;
;
```

#### You can use `field` keyword to access hidden backing field::
```cs
class SomeClass

public Int32 SomeProperty:
  get; // Will return (backing field value)
  set:
    field = value + 10 // Will set (backing field value) to (new value + 10)
  ;
;

public Int32 SomeProperty2:
  get:
    return field - 10 // Will get (backing field value - 10)
  ;
  set; // Will set (backing field value)
;
```
> Yep, field keyword we are waiting for 7 years in C#.

#### You can also use shorten syntax. Singleline shorten syntax has implicit return:
```cs
class SomeClass

public Int32 SomeProperty:
  get: field - 20
  set: field = value + 10
;
```