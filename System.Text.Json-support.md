Morestachio supports the direct access to the JsonDocument and JsonElement types. Using the [![Nuget Morestachio System.Text.Json](https://img.shields.io/nuget/v/Morestachio.System.Text.Json?label=Morestachio.System.Text.Json)](https://www.nuget.org/packages/Morestachio.System.Text.Json/)  nuget package, you can enable `IValueConverter` by calling the extension method `WithSystemTextJsonValueResolver` on any `IParserOptionsBuilder` like this:

```csharp
var document = await ParserOptionsBuilder.New()
             .WithSystemTextJsonValueResolver()
             ...
             .BuildAndParseAsync();

```

The template can now access any Json document directly like this:

```csharp
var jsonDocument = System.Text.Json.JsonDocument.Parse(jsonText);
document.CreateRenderer().RenderAndStringify(jsonDocument);
```