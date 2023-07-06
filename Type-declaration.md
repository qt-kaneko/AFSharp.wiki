- Types are file-scoped, you can't declarate 2 types in single file
```cs
class SomeClass

// ...
```

```cs
struct SomeStruct

// ...
```

```cs
enum SomeEnum

// ...
```

- Types can implement interfaces or inherit another types with :
```cs
class SomeClass : IDisposable, SomeAnotherClass

// ...
```

```cs
struct SomeStruct : IDisposable

// ...
```