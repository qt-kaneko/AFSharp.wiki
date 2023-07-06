- Destructors are declared with `~this` syntax:
```cs
class SomeClass

~this(): // Destructor can't have accessibility modifiers
  // ...
;
```