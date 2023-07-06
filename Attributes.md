- Only 1 attribute can be declared per `[]`
- `()` can be omitted with parameterless constructor:
```cs
[StructLayout(LayoutKind.Sequential)]
class SomeClassWithAttribute

[DebuggerStepThrough]
void SomeMethodWithAttribute():
  // ...
;
```