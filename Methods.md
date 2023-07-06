- Method body is declared with `: ;`:
```cs
class SomeClass

void SomeMethod():
  // ...
;

public void SomePublicMethod():
  // ...
;
```

- Abstract and virtual methods can have no body:
```cs
public virtual void SomeVirtualMethod();
public abstract void SomeAbstractMethod();
```

- If method is single line it has implicit return:
```cs
public Int32 SomeMethodWithReturn(): 10
```