With the use of the `IMorestachioFormatterService` you can inject services into your formatters or make objects available via the `$services` variable.

## Service in Formatter

To prepare an object to be used as a service, you have to add it the `IMorestachioFormatterService` via `ParserOptionsBuilder.New().WithService(service)`. The `IMorestachioFormatterService` implements the `IServiceProvider` interface and you add services directly via one of the following methods:

```csharp
public interface IMorestachioFormatterService : IServiceProvider, ISealed
{
...
        /// <summary>
	///     Adds a new Service to the Service collection
	/// </summary>
	void AddService<T, TE>(TE service) where TE : T;

	/// <summary>
	///     Adds a new Service to the Service collection
	/// </summary>
	void AddService<T>(T service);

	/// <summary>
	///     Adds a new Service factory to the Service collection
	/// </summary>
	void AddService<T, TE>(Func<TE> serviceFactory) where TE : T;

	/// <summary>
	///     Adds a new Service factory to the Service collection
	/// </summary>
	void AddService<T>(Func<T> serviceFactory);
...
}
```

You can ether add the service instance directly or use the factory methods. When added to the `IMorestachioFormatterService` all services are put into the `IMorestachioFormatterService.ServiceCollection` collection. When its time to call a formatter, the list is taken and some runtime specific objects are added, such as:
- ParserOptions
- ScopeData
- ILogger
So you can use those in your formatters. Note: all objects listed above are only available for formatters not via the $service variable!.

## Consume services in Formatters

To get a service within a formatter you simply add an parameter to your function, matching the type and annotated with the `ExternalDataAttribute`.      
*Example ToString formatter*
```csharp
[MorestachioFormatter("ToString", "Formats a value according to the structure set by the argument")]
public static string Formattable(IFormattable source, string argument, [ExternalData]ParserOptions options)
{
	return source.ToString(argument, options.CultureInfo);
}
```

this example shows the build-in ToString formatter. It is injected with the ParserOptions.

## Consume services in template

Another use-case is the consumption of a service directly within your template. To access any explicitly added service, you can access the `$services` variable directly in your template and handle it the same as an object where all properties are named like the type the service has. 

The example uses the optional Build-In `FileSystemService`    
*Example $service with FileSystemService*
```csharp
var template = @"{{$services.FileSystem.File.Create(FileName)}}";
var options = await ParserOptionsBuilder.New().WithTemplate(template).WithFileSystem(() => new FileSystemService(tempDirectory)).BuildAndParseAsync();
```