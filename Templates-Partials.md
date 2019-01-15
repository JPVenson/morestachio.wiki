# NOTE Template Partials are now included
# This page only exists for Example usage of alternatives












As mentioned before there is no **build-in** way in using partials. But you can create some kind of Object-Templates by yourself with help of the Formatter syntax.

(the following method is currently just a workaround. If there is public interest from the OSS community it will be better supported)

### Step 1: Store the static template somewhere:

There are a lot ways how to store or recreate the template in a central place, for this example we will assume the following:

```
public class ObjectWithStaticTemplate{
    public string Name { get; set; }
    public string Tel { get; set; }
    public string Street { get; set; }

    public string Render(string outputType)
    {
        if(outputType == "html"){
            return RenderAsHtml();
        }
        if(outputType == "csv"){
            return RenderAsCsv();
        }
    }

    public string RenderAsHtml()
    {
        return $"<address>{Name}</br><tel>{Tel}</tel></br>{Street}</address>"
    }

    public string RenderAsCsv()
    {
        return $"{Name},{Tel},{Street}"
    }
}
``` 
### Step 2: Add a formatter for ObjectWithStaticTemplate
Next we will add a formatter for this object that when its used, it will call the Render function and return the "partial"

``` 
var myOptions = new Morestachio.ParserOptions("{{.(html)}}");
myOptions.AddFormatter<ObjectWithStaticTemplate, string, string>((ObjectWithStaticTemplate value, string argument) => {
    return value.Render(argument);
});
``` 
Note the `.()` syntax. The dot will select the current scope, which in our case is just the object we will give to morestachio, on that we can call a formatter with the `()`. If you want to format the current object you always have to use this syntax.

It is also possible to call morestachio inside the `Render` method to enable formatting with morestachio on this object. But in that case you will not have access to the root template. That would be like this:
### Step 2 1/2: Recusive Morestachio

```
public class ObjectWithStaticTemplate{
    public string Name { get; set; }
    public string Tel { get; set; }
    public string Street { get; set; }

    public string Render()
    {
        return Morestachio.Parser(new Morestachio.ParserOptions("{{Name}},{{Tel}},{{Street}}")).CreateAndStringify(this);
    }
}
``` 