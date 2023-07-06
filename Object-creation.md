#### Objects are created **without new keyword**:
```cs
objectValue: Object()
stringValue: String('a', 10)
```
> Why to write `new` if there is no explicit heap/stack allocation.

#### Also named arguments are supported using `name: value` syntax:
```cs
stringValue: String(c: 'a', count: 10)
```