Morestachio offers native support for Json related types from a Newtonesoft.Json package by providing the [![Nuget Morestachio Json](https://img.shields.io/nuget/v/Morestachio.Newtonsoft.Json?label=Morestachio.Newtonsoft.Json)](https://www.nuget.org/packages/Morestachio.Newtonsoft.Json/) nuget package. When deserializing a Json document, you might not always have an object structure for that document or you have simply to many or dynamic Json documents. In that case you can use the `JsonNetValueResolver` from the `Morestachio.Newtonsoft.Json` project.

To enable the `JsonNetValueResolver`, pull the NugetPackage and set the ValueConverter:

```csharp
ParserOptionsBuilder.New()
    .WithTemplate(...)
    .WithValueConverter(new Morestachio.Newtonsoft.Json.JsonNetValueResolver());

```

When enabled, Morestachio can use objects of type:

- JObject 
- JValue 
- JArray 