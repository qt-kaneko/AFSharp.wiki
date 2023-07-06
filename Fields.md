#### Fields are declared similar to variables:
```cs
class SomeClass

public Int32 SomeField
public Int32 SomeInitializedField: 10
public SomeOmittedTypeField: 20
```

#### You can set base class fields using `=`
```cs
class SomeClass : SomeBaseClass

public Int32 SomeField: 30

SomeBaseField = 20 // Sets base class field
```
> So you won't have to create constructor to init fields.