Morestachios Parser creates an Document-Tree for your Template. It can be serialized and can be reused so you only have to parse a Template once. The Document-Tree is stored inside the `Document` Property of the `MorestachioDocumentInfo` you obtain by calling `Parser.ParseWithOptions(ParserOptions parsingOptions)`.

### Xml

For an template of `I am <Text> {{Data.data.test().next(arg).(last)}}` Morestachio will generate an XML that looks like this:

_Example Xml_
```xml
<?xml version="1.0"?>
<MorestachioDocument MorestachioVersion="4.3.0.0">
  <Children>
    <ContentDocumentItem ExpressionStart="1:1">
      <Value xml:space="preserve">I am &lt;Text&gt; </Value>
    </ContentDocumentItem>
    <PathDocumentItem ExpressionStart="1:48" EscapeValue="True">
      <ExpressionMultiPart Location="1:15">
        <Expression Location="1:14">
          <Path>
            <DataPath>Data</DataPath>
            <DataPath>data</DataPath>
          </Path>
          <Format FormatterName="test" />
        </Expression>
        <Expression Location="1:30">
          <Format FormatterName="next">
            <Argument Location="1:37">
              <Expression Location="1:36">
                <Path>
                  <DataPath>arg</DataPath>
                </Path>
              </Expression>
            </Argument>
          </Format>
        </Expression>
        <Expression Location="1:40">
          <Path>
            <SelfAssignment />
          </Path>
          <Format FormatterName="">
            <Argument Location="1:43">
              <Expression Location="1:42">
                <Path>
                  <DataPath>last</DataPath>
                </Path>
              </Expression>
            </Argument>
          </Format>
        </Expression>
      </ExpressionMultiPart>
    </PathDocumentItem>
  </Children>
</MorestachioDocument>
```

Code:
```csharp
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

### Json
For the Json Serialization but also for Binary serialization all DocumentItems rely on the ISerializable interface. That has the great benefit of reduced code as there is no duplicated code for serialization to Json and Binary but with that benefit comes also a drawback for JSON. As normal JSON structure is typeless and we are serializing lists of IDocumentItem we have to add the expected type to it. The BinaryFormatter that can be used for binary serializing, does this automatically but not Json.Net. When using Json.Net you must set the `TypeNameHandling` option of your `JsonSerializerSettings` to `TypeNameHandling.Objects`.

_Example Json_
```javascript
{
  "$type": "Morestachio.Document.MorestachioDocument, Morestachio",
  "Kind": "Document",
  "ExpressionStart": null,
  "MorestachioVersion": "4.0.2.0",
  "Children": [
    {
      "$type": "Morestachio.Document.ContentDocumentItem, Morestachio",
      "Kind": "Content",
      "ExpressionStart": "1:1",
      "Value": "I am <Text> ",
      "Children": []
    },
    {
      "$type": "Morestachio.Document.PathDocumentItem, Morestachio",
      "Kind": "Expression",
      "ExpressionStart": "1:15",
      "MorestachioExpression": {
        "$type": "Morestachio.Framework.Expression.MorestachioExpressionList, Morestachio",
        "Expressions": [
          {
            "$type": "Morestachio.Framework.Expression.MorestachioExpression, Morestachio",
            "PathParts": [
              {
                "Key": "Data",
                "Value": 0
              },
              {
                "Key": "data",
                "Value": 0
              }
            ],
            "Formats": [],
            "FormatterName": "test",
            "Location": "1:14"
          },
          {
            "$type": "Morestachio.Framework.Expression.MorestachioExpression, Morestachio",
            "PathParts": [],
            "Formats": [
              {
                "$type": "Morestachio.Framework.Expression.ExpressionArgument, Morestachio",
                "Name": null,
                "MorestachioExpression": {
                  "$type": "Morestachio.Framework.Expression.MorestachioExpression, Morestachio",
                  "PathParts": [
                    {
                      "Key": "arg",
                      "Value": 0
                    }
                  ],
                  "Formats": [],
                  "FormatterName": null,
                  "Location": "1:36"
                },
                "Location": {
                  "$type": "Morestachio.Framework.CharacterLocation, Morestachio",
                  "Line": 1,
                  "Character": 37
                }
              }
            ],
            "FormatterName": "next",
            "Location": "1:30"
          },
          {
            "$type": "Morestachio.Framework.Expression.MorestachioExpression, Morestachio",
            "PathParts": [
              {
                "Key": null,
                "Value": 3
              }
            ],
            "Formats": [
              {
                "$type": "Morestachio.Framework.Expression.ExpressionArgument, Morestachio",
                "Name": null,
                "MorestachioExpression": {
                  "$type": "Morestachio.Framework.Expression.MorestachioExpression, Morestachio",
                  "PathParts": [
                    {
                      "Key": "last",
                      "Value": 0
                    }
                  ],
                  "Formats": [],
                  "FormatterName": null,
                  "Location": "1:42"
                },
                "Location": {
                  "$type": "Morestachio.Framework.CharacterLocation, Morestachio",
                  "Line": 1,
                  "Character": 43
                }
              }
            ],
            "FormatterName": "",
            "Location": "1:40"
          }
        ],
        "Location": {
          "$type": "Morestachio.Framework.CharacterLocation, Morestachio",
          "Line": 1,
          "Character": 15
        }
      },
      "EscapeValue": true,
      "Children": []
    }
  ]
}
```

_Example Code Json_ _(Note the Formatting option is only for the sake of readability)_
```csharp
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
