#### Method body is declared with `: ;`:
```cs
class SomeClass

void SomeMethod():
  // ...
;

public void SomePublicMethod():
  // ...
;
```
> More standardization: no more controversies where to set `{`.

#### Abstract and virtual methods can have no body:
```cs
public virtual void SomeVirtualMethod();
public abstract void SomeAbstractMethod();
```
> So you dont have to write `virtual void Foo() {}`.

#### If method is single line it has implicit return:
```cs
public Int32 SomeMethodWithReturn(): 10
```