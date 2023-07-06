- Generics have similar syntax to C++ templates, or to C# attributes:
```cs
<T>
class SomeClassWithGeneric

<U>
void SomeMethodWithGeneric():
  // ...
;

<U: IDisposable>
void SomeMethodWithGenericConstrain():
  // ...
;

<U: IDisposable>
<V: ISerializable>
void SomeMethodWith2GenericConstrains():
  // ...
;