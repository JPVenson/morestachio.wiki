Morestachios Parser creates an Document-Tree for your Template. It can be serialized and can be reused so you only have to parse a Template once. The Document-Tree is stored inside the `Document` Property of the `MorestachioDocumentInfo` you obtain by calling `Parser.ParseWithOptions(ParserOptions parsingOptions)`.

### Xml

For an template of `I am <Text> {{Data.data('test')}}` Morestachio will generate an XML that looks like this:

_Example Xml_
```
<?xml version="1.0"?>
<MorestachioDocument Kind="Document">
  <Children>
    <ContentDocumentItem Kind="Content" ExpressionStart="1:1">
      <Value>I am &lt;Text&gt; </Value>
    </ContentDocumentItem>
    <IsolatedContextDocumentItem Kind="IsolatedContext" ExpressionStart="1:13">
      <Children>
        <CallFormatterDocumentItem Kind="CallFormatter">
          <Value>Data.data</Value>
          <FormatString Name="">
            <ContentDocumentItem Kind="Content">
              <Value>test</Value>
            </ContentDocumentItem>
          </FormatString>
        </CallFormatterDocumentItem>
        <PrintContextValue Kind="PrintExpression" />
      </Children>
    </IsolatedContextDocumentItem>
  </Children>
</MorestachioDocument>

```

Code:
```
public XmlSerializer XmlSerializer { get; }

public DocumentTreeFixture()
{
	XmlSerializer = new XmlSerializer(typeof(MorestachioDocument));
}

public string SerializeXmlToText(object obj)
{
	using (var ms = new MemoryStream())
	{
		XmlSerializer.Serialize(ms, obj);
		return Encoding.UTF8.GetString(ms.ToArray());
	}
}

public IDocumentItem DeSerializeXmlToText(string xmltext)
{
	using (var ms = new MemoryStream(Encoding.UTF8.GetBytes(xmltext)))
	{
		return XmlSerializer.Deserialize(ms) as IDocumentItem;
	}
}

[Test]
public void TestDocumentIsXmlSerilizable()
{
	var template = "I am <Text> {{Data.data('test')}}";
	var morestachioDocumentInfo = Parser.ParseWithOptions(new ParserOptions(template));
	var text = SerializeXmlToText(morestachioDocumentInfo.Document);
	var deserialized = DeSerializeXmlToText(text);
}
```

### Json & Binary
For the Json Serialization but also for Binary serialization all DocumentItems rely on the ISerializable interface. That has the great benefit of reduced code as there is no duplicated code for serialization to Json and Binary but with that benefit comes also a drawback for JSON. As normal JSON structure is typeless and we are serializing lists of IDocumentItem we have to add the expected type to it. The BinaryFormatter that can be used for binary serializing, does this automatically but not Json.Net. When using Json.Net you must set the `TypeNameHandling` option of your `JsonSerializerSettings` to `TypeNameHandling.Objects`.

_Example Json_ _(Note the Formatting option is only for the sake of readability)_
```
public DocumentSerializerJsonNetStrategy()
{
	jsonSerializerSettings = new JsonSerializerSettings();
	jsonSerializerSettings.Formatting = Formatting.Indented;
	jsonSerializerSettings.TypeNameHandling = TypeNameHandling.Objects;
}

JsonSerializerSettings jsonSerializerSettings;

public string SerializeToText(IDocumentItem obj)
{
	return JsonConvert.SerializeObject(obj, jsonSerializerSettings);
}

public IDocumentItem DeSerializeToText(string text)
{
	return JsonConvert.DeserializeObject<MorestachioDocument>(text, jsonSerializerSettings);
}
```
