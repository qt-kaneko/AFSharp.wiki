#### Generics have similar syntax to C++ templates, or to C# attributes:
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
```
> Especially when you have a lot of generics with constrains your method declaration becomes really long, that's why now they are splitted.