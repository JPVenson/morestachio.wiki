Morestachio can be used with Formatters.

A Formatter is custom .net code that can be invoked from within the Template to format a value for display.
Formatters are managed by the `MorestachioFormatterService`. This class holds and executes all Formatters that are called via the `Path.To.Data.FormatAs()` syntax. The last part of the Path is seen as the name of the formatter that should be invoked, its just like a normal function you call from c# code.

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

#### Value Converter

Morstachio understands the basic .net conversion like converting an string value from the template for an int argument used in the arguments of an formatter. You can extend this list of formatters globally and per function argument.

To extend the global list of formatters just add your implementation of `IFormatterValueConverter` to the used MorestachioFormatterService. If you want to specify a formatter that should be always used for a certain argument, you can annotate the parameter with the `FormatterValueConverterAttribute`
