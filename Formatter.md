Morestachio can be used with Formatters.

A Formatter is custom .net code that can be invoked from within the Template to format a value for display.
Formatters are managed by the `MorestachioFormatterService`. This class holds and executes all Formatters that are called via the `Path.To.Data.FormatAs()` syntax. The last part of the Path is seen as the name of the formatter that should be invoked, its just like a normal function you call from c# code.

An Formatter call is build like this:

```
path
   : property_name
   | dot

dot
   : [formatter_name]

'('
   : '"|'' string '"|''
   | expression
   | [',']

')'
   : [path]
```

# Formatter Framework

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
```
You can add the whole class`s formatters by calling the `AddFromType` Extension method from your ParserOptions like this:
```
ParserOptions.Formatters.AddFromType(typeof(StringFormatter));
```

In difference to the single type single formatter usage of Morestachio lib, this syntax also supports Generic types and extended mapping of types to formatters. You must annotate the method with the `MorestachioFormatter` and define a name for it. 

The Formatter Framework understands Generics for any parameter.

## Formatters without name

You can add formatters with `null` or simply with an empty name. To call such formatters on an complex path you can easily set an `.` in between the path and the `()` like this:
```
{{Data.Path.To.Value.()}}
```
and to call an named formatter type the formatters name as part of the path

```
{{Data.Path.To.Value.NameOfFormatter()}}
```

## Formatter arguments

You can ether give an string or an expression as an argument to the Formatter.

### Formatter string
```
{{Data.Path.To.Value.NameOfFormatter("i am a string value")}}
```
Escaping formatter values
In general all formatter arguments are considered strings or references. You must escape every string with ether " or ' if you write something without escaping it, it will be considered an expression to a property. To escape the string keyword write " or '.

### Example of escaping

`{{this.is.a.valid.formatter("a string, with a comma, and other {[]}{§$%& stuff. also a escaped \" and \\" and so on")}}`

Hint
> When using a Formatter with an tilde operator (~) for formatting an root object take note that you cannot access the current scope. For example:

```
{{#Data.Data}} <-- Scopes to Data.Data
{{ValueInDataData}} <-- Access values inside Data.Data
{{~Data.Foo(ValueInDataData)}} <--not possible
{{/Data.Data}}
```

> this is by design, as when using the ~ operator you scope the whole expression that follows to the Root object.

### Expressions

To include a other value of the Model in a formatter just use Path in the place of the parameter. Can be combined with `[Name]Path.To.Value`.

You can also call Formatter within the expression and give them individual arguments that can also be ether a string or an expression.

## Value Converter

Morstachio understands the basic .net conversion like converting an string value from the template for an int argument used in the arguments of an formatter. You can extend this list of formatters globally and per function argument.

To extend the global list of formatters just add your implementation of `IFormatterValueConverter` to the used MorestachioFormatterService. If you want to specify a formatter that should be always used for a certain argument, you can annotate the parameter with the `FormatterValueConverterAttribute`
