Morstachio supports Multiple kinds of Formatter it differs from 2 general kinds of Formatter.

### Basic Formatter Functions
In this case we talk about using the `ParserOptions.Formatters` directly. With this object of type `FormatterMatcher` we can add a Delegate that will be executed as when called on a specific type. By doing so we only can add One formatter for One type and never more. This Delegate can have any kind of syntax it can be ether a `Func` or a `Action` with one or more arguments in both case. If the first parameter of both the `Action` or `Func` is ether of the same type or can be converted to it, it is considered the "source" parameter and will be set to the value the formatter is called on.

_Example of an Basic formatter with Source value_
```
var options = new ParserOptions("{{AString(FirstButNoSelf, 1)}}");
//Valid!
options.Formatters.AddFormatter<string>(new Func<string, string, string, string>((@this, firstArg, lastArg) =>
	 {
		 //@this == value of AString
		 //firstArg == FirstButNoSelf
		 //firstArg == 1
		 return "fooba";
	 }));
//Valid!
options.Formatters.AddFormatter<string>(new Action<int>((notThis) =>
	 {
		 //@notThis == other argument
	 }));

//Also Valid!
options.Formatters.AddFormatter<string>(new Func<object, object, object, object>((@this, firstArg, lastArg) =>
	 {
		 //@this == value of AString
		 //firstArg == FirstButNoSelf
		 //firstArg == 1
		 return "fooba";
	 }));

//Also Valid but Dangerous! As object will ALWAYS matched successful and this formatter is the first one added, it will
//prevent all other formatters to be matched
options.Formatters.AddFormatter<object>(new Func<object, object, object, object>((@this, firstArg, lastArg) =>
	 {
		 //@this == value of AString
		 //firstArg == FirstButNoSelf
		 //firstArg == 1
		 return "fooba";
	 }));
```

You have limited control over this default assumptions by using the return value of `AddFormatter`. With this result value you can also define that the last value (if its of type of an Array) is an Rest parameter. To allow this the last parameter in you Delegate **MUST** be of type `object[]`.

_example of rest parameter_

```
options.Formatters.AddFormatter<string>(new Func<string, object[], string>((string @this, object[] rest) =>
	 {
		 //@this == value of AString
		 //rest == array of arguments
		 return "fooba";
	 })).MetaData.LastIsParams();
```
By using the Return value of `AddFormatter` you can also name your parameters. Morestachio supports this directly within the Language. If you format a value without using the `[Name]Value` syntax only the position of parameters matter. With the Name-Value syntax you can interchange positions of parameters within a Morestachio template.
By Default the name of methods parameter is used but you are able to change the names with `Formatters.AddFormatter(...).MetaData.SetName(oldName: string, name: string)`.

_Example of named parameters_

```

```
