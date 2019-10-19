Morstachio supports Multiple kinds of Formatter it differs from 2 general kinds of Formatter.

A Formatter is custom .net code that can be invoked from within the Template to format a value for display.

# Basic Formatter Functions (**Will be obsolete in the next major version!**)
In this case we talk about using the `ParserOptions.Formatters` directly. With this object of type `FormatterMatcher` we can add a Delegate that will be executed as when called on a specific type. By doing so we only can add One formatter for One type and never more. This Delegate can have any kind of syntax it can be ether a `Func` or a `Action` with one or more arguments in both case. If the first parameter of both the `Action` or `Func` is ether of the same type or can be converted to it, it is considered the "source" parameter and will be set to the value the formatter is called on.

_Example of an Basic formatter with Source value_
```
var options = new ParserOptions("{{AString("FirstButNoSelf", "1")}}");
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
var options = new ParserOptions("{{AString([methodArg]"FirstButNoSelf", [ReNamed]"1")}}");

options.Formatters.AddFormatter<string>(new Func<object, object, string>((object aVeryStrangeName, object methodArg) =>
{
	//@this == value of AString
	//rest == array of arguments
	return "fooba";
})).MetaData.SetName("aVeryStrangeName", "ReNamed");
```
As you can see First the order of Parameter are switched and we have written the [Name]Value syntax within the call of the formatter. Its ensures that each parameter value is assigned to the right parameter within the formatter.

### Escaping formatter values
In general all formatter arguments are considered strings or references. You must escape every string with ether " or ' if you write something without escaping it, it will be considered an expression to a property. To escape the string keyword write \" or \'.

_Example of escaping_ 

`{{this.is.a.valid.formatter("a string, with a comma, and other {[]}{§$%& stuff. also a escaped \" and \\" and so on")}}`

> #### Hint
> When using a Formatter with an tilde operator (~) for formatting an root object take note that you cannot access the current scope. For example 
```
{{#Data.Data}} <-- Scopes to Data.Data
{{ValueInDataData}} <-- Access values inside Data.Data
{{~Data.Foo(ValueInDataData)}} <--not possible
{{/Data.Data}}
```
> this is by design, as when using the `~` operator you scope the whole expression that follows to the Root object.
### Expression
To include a other value of the Model in a formatter just use `Path` in the place of the parameter. Can be combined with `[Name]Path.To.Value`.

You can also call Formatter within the expression and give them individual arguments that can also be ether a string or an expression.

## Attribute based configuration
If you don`t want to set the names and rest parameter with the fluid syntax, you can also annotate a method with it and give it to morestachio like this:

```
void ParseString([Attributes.FormatterArgumentName("ReNamed")]string aVeryStrangeName, object methodArg)
{

}
var options = new ParserOptions("{{AString([methodArg]"FirstButNoSelf", [ReNamed]"1")}}");
options.Formatters.AddFormatter<string>((Action<string, object>)ParseString);
```
With this you could also use the `params` keyword from c# to define a rest parameter and with using the method itself you can also define where the Source parameter is by using the `SourceObjectAttribute`.

# Formatter Framework
There is another method in writing Formatters shipped with Morestachio. The Formatter.Framework. This framework is mapping multiple formatters for the same type by using a "Name" parameter. It also introduces a more detailed level of MetaData for all levels of the Formatter that can be easily used for displaying it to the user to inform them about what formatters are available to them. 

The Formatter Framework is build for mapping C# functions to be used within Morestachio. You can add Static methods directly by calling:

```
public static class StringFormatter
{
	[MorestachioFormatter("reverse", "XXX")]
	public static string Reverse(string originalObject)
	{
		return originalObject.Reverse().Select(e => e.ToString()).Aggregate((e, f) => e + f);
	}

	[MorestachioFormatter("reverse-arg", "XXX")]
	public static string ReverseWithArgSuccess(string originalObject, string argument)
	{
		return argument;
	}

	[MorestachioFormatter("fod", "XXX")]
	public static T GenericTest<T>(IEnumerable<T> originalObject)
	{
		return originalObject.FirstOrDefault();
	}
}

var formatterService = new MorestachioFormatterService();
formatterService.AddFromType(typeof(StringFormatter));

```
In difference to the single type single formatter usage of Morestachio lib, this syntax also supports Generic types and extended mapping of types to formatters. You must annotate the method with the `MorestachioFormatter` and define a name for it. This name parameter is usally the first argument in a formatter and is bound to the "[Name]" argument. So you cannot define a parameter that is called "Name" explicitly in the Framework. If you have a Formatter that looks like this:
```
[MorestachioFormatter("invalid", "XXX")]
public static void Invalid(string Name) //mark that "Name" is upper cased
{
}
```
you have to rename the argument with a `FormatterArgumentName` like this:
```
[MorestachioFormatter("invalid", "XXX")]
public static void Invalid([FormatterArgumentName("Name2")]string Name)
{
}
```
With the `MorestachioFormatterInputAttribute` you can set additional MetaData like which parameter is the rest argument and set the name overwrites.


#### Value Converter

Morstachio understands the basic .net conversion like converting an string value from the template for an int argument used in the arguments of an formatter. You can extend this list of formatters globally and per function argument.

To extend the global list of formatters just add your implementation of `IFormatterValueConverter` to the used MorestachioFormatterService. If you want to specify a formatter that should be always used for a certain argument, you can annotate the parameter with the `FormatterValueConverterAttribute`
