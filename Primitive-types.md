#### There are no _primitive_ types keywords in AF#

> You won't have to specify type explicitly in most cases anyway

| C# type | .NET type | | C# type | .NET type |
|---------|-----------|-|---------|-----------|
| sbyte   | SByte     | | float   | Single    |
| byte    | Byte      | | double  | Double    |
| short   | Int16     | | nint    | IntPtr    |
| ushort  | UInt16    | | nuint   | UIntPtr   |
| int     | Int32     | | string  | String    |
| uint    | UInt32    | | object  | Object    |
| long    | Int64     | | dynamic | Object    |
| ulong   | UInt64    | 

#### Strings are created using \`text` instead of "text" syntax
```cs
`some text`
```
> Because there are cases when you need "" inside your string and to escape them everytime is meh.

#### Strings can be interpolated by default using `{}`
```cs
`some {value} text`
```