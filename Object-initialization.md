```cs
struct SomeValue

public Int32 SomeInt

public this(someAnotherInt):
  // ...
;
```

#### You can initialize fields with `=`:
```cs
someValue: SomeValue(
  10 // someAnotherInt
  SomeInt = 12 // Initialization
)
```
```cs
someValue: SomeValue(
  someAnotherInt: 10 // Named argument
  SomeInt = 12 // Initialization
)
```
> If it is constructor-like thing, why not to put it in constructor?