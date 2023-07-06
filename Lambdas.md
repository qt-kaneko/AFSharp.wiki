- Multiline lambdas are declared using `: ;`:
```cs
someLambda: ():
  Console.WriteLine(`Test`)
  Console.WriteLine(`Test2`)
;
```

- Multiline lambdas as method arguments are declared without `;`:
```cs
SomeMethod(():
  Console.WriteLine(`Test`)
  Console.WriteLine(`Test2`)
, 10) // 10 is second argument
```

- Singleline lambdas have implicit return:
```cs
someLambda: (): 10

SomeMethod((): `test`, 10) // 10 is second argument
```