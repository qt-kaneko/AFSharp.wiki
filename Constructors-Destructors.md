#### Constructors are declared with `this` keyword:
```cs
class SomeClass

public this():
  // ...
;

// Constructors can have overloads
public this(Int32 someInt):
  // ...
;
```

#### Destructors are declared with `~this` syntax:
```cs
class SomeClass

~this(): // Destructor can't have accessibility modifiers
  // ...
;
```
> So you won't have to write ThisLongTypeNameAgainAndAgain.