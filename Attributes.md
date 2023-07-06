#### Only 1 attribute can be declared per `[]`. `()` can be omitted with parameterless constructor:
```cs
[StructLayout(LayoutKind.Sequential)]
class SomeClassWithAttribute

[DebuggerStepThrough]
void SomeMethodWithAttribute():
  // ...
;
```
> More standardization: why we have to choose how to write, single-line or multi-line.