There is no **build in** functionality for localisation but its very simple to rebuild it with the help of Formatters. You could create a Formatter that can be executed on an class you have created and then translate it within the Formatter. I use the C# `Resource` object in most cases as my translations are normally located inside them:

Assume Model:

```
public class MyModel {
    public Resources Localisations { get; set; }
    public string Name { get; set; }
}
```

Then we will add a Formatter on that object:
```
var myOptions = new Morestachio.ParserOptions("{{Localisations("salutation")}} {{Name}}");
myOptions.AddFormatter(new Func<Resources, string, string>((Resources value, string argument) => {
    return value.GetString(argument);
}), "Localisations");
```