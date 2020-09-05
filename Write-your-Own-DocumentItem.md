With version 3.0 you can inject your own tokens into Morestachio. Part of the process is creating your own DocumentItem that inherts `IDocumentItem`. When implementing this interface you must take care of some points.

- Implement support for Serialization.
- Implement IEquality Support

You can Implement support for Serialization. This includes XML and Binary serialization and is done by 2 steps:

For Binary you must provide a constructor that matches this pattern:

```csharp
public .ctor(SerializationInfo info, StreamingContext context) : base(info, c)
{...}
```
**(don't forget to call the base constructor!)**

you should also overwrite the `SerializeBinaryCore(SerializationInfo info, StreamingContext context)` method that will be called when serialization happens.

for xml support you can simply overwrite the `SerializeXml(XmlWriter writer)` and `DeSerializeXml(XmlReader reader)` methods. In the case of XML its worth noting that at the time of calling this methods, the xml element and its attributes are already written and after leaving your method the children of your DocumentItem will be written so do not close the parent tag at this point.