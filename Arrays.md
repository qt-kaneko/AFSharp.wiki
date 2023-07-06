#### Arrays can be declared with `Type[element0, element1...]` syntax:
```cs
someIntArray: Int32[1, 2, 3]

someEmptyIntArray: Int32[]
```
> It looks like calling constructor e.g. `Int32()`, but for arrays.

#### Array type also can be omitted:
```cs
someIntArray: [1, 2, 3]

SomeMethod([Object(), Object()])
```
> There are a lot of cases when you need to pass array of objects as argument, and this argument is not params. You write new[] and C# tells you that it doesn't know what type this array should be and you write new VeryLongTypeNameYepItIs[].

#### Empty array with length N can be created with `length:` syntax:
```cs
someArray: Int32[length: 10] // Will create array of ints with length 10
```
> If it looks like calling constructor, then why not to use named argument syntax?