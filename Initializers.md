- Initializer is public constructor that is applied before any other constructor:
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

Public API of SomeClass from this example will be
- `SomeClass(Int32 someInt)`
- `SomeClass(Int32 someInt, String someString)`