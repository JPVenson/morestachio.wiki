> Please note: Operator formatters are still considered an Experimental feature. That means that there are possible some bugs present that are not covered by any test

Operators are considered a special kind of formatters. They are not invoked via the `Name.()` syntax but instead uses special characters. You have to implement operators by yourself. A list of predefined operators can be found in the list of all Formatters: https://github.com/JPVenson/morestachio/wiki/Predefined-Formatter 

To define a custom operator you have to create a formatter function that declares the `MorestachioOperatorAttribute` and set the desired operator enum. The Enum values are then translated in the template to the corresponding operator char/s, like `OperatorTypes.Add` can be invoked by calling `{{Data + Data}}` in your template. Note: An operator formatter can only take two arguments and _can_ return a new value.

Operators follow the Left-To-Right logic. That means that an chained operator like this `{{A + B + C}}` will be executed as follows:
- Get value from A -> AVal
- Get value from B -> BVal
- AVal + BVal = ABVal
- Get value from C -> CVal
- ABVal + CVal

To change that you _currently_ have to use a litte trick. Morestachio does not understand Brackes for Operators but if we add a placeholder formatter that does nothing else but return the one value it gets like this:
```csharp
parsingOptions.Formatters.AddSingleGlobal<object, object>(f =>
{
	return f;
}, "Self");
```

We can write an expression that calls the `Self` formatter like this: `{{A + Self(B + C)}}`. This will be executed as follows:
- Get value from A -> AVal
- Get Arguments for Self():
  - Get value from B -> BVal
  - Get value from C -> CVal
  - BVal + CVal -> BCVal
  - Call Self with BCVal -> SelfVal
- AVal + SelfVal

> Why no support for ()?
> That (as of current state) would be an ambigues match with the parameterless ToString formatter. Morestachio would not know if you ether want to invoke the ToString formatter that does not declare a name nor has any arguments or if you want to group the operators together. 