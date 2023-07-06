- Arrays can be declared with `Type[element0, element1...]` syntax:
```cs
someIntArray: Int32[1, 2, 3]

someEmptyIntArray: Int32[]
```

- Array type also can be omitted:
```cs
someIntArray: [1, 2, 3]

SomeMethod([Object(), Object()])
```

- Empty array with length N can be created with `length:` syntax:
```cs
someArray: Int32[length: 10] // Will create array of ints with length 10
```