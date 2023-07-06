#### Types are file-scoped, you can't declare 2 types in single file:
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
> Less tabulation - more space for code.
> More standardization: everyone thinks that one type per file is the best for readability.

#### Types can implement interfaces or inherit another types using `:`:
```cs
class SomeClass : IDisposable, SomeAnotherClass

// ...
```
```cs
struct SomeStruct : IDisposable

// ...
```