# Path Syntax
With the use of dots you can navigate down the tree of objects.
**Example**
```
{{root.sub.sub.sub.sub.sub}}
```
# Scopeing / If
To emit or omit parts of your template you can scope to it be prefixing your path with #
**Example**
```
{{#root.subA.subB}}
{{.}} <-This emits "yourself"
{{/root.subA.subB}}
```
while in a scope you can navigate up 1 or more levels with `../`
**Example**
```
{{#root.subA.subB}}
{{../subB}}
{{/root.subA.subB}}
```
or go directly back to the root with ~
**Example**
```
{{#root.subA.subB}}
{{~root.subA}}
{{/root.subA.subB}}
```
apart from that the `#` keyword does also fit the need for an "if exists" statement. Any value that does not fit the `DefinitionOfFalse` will be rendered within a scope. The `DefaultDefinitionOfFalse` is stored in a static variable of the `ContextObject` but can be overwritten by setting the `DefinitionOfFalse`.
If you want to render a scope if the DefinitionOfFalse is valid then you can use the `{{^root.}}` keyword.

The `DefaultDefinitionOfFalse` is currently as folloring:
- value is not null
- *If* value is `bool` *Then* value is not `false`
- *If* value is `double` *Then* value is not `0`
- *If* value is `int` *Then* value is not `0`
- *If* value is `string` *Then* value is not `String.Empty`
- *If* value is `IEnumerable` *Then* value is not Empty


# Each / Every
you can iterate collections with `{{#each path}}` or enumerate objects with `{{#each path.?}}`
**Example Each**
```
{{#each root.collection}}
{{prop.a.b}}
{{/each}}
```
**Example Every**
```
{{#each root.object.?}}
{{Key}} <-Emits the name/key of the property or Key of IDictionary<string,object> respectively
{{Value}} <-Emits the value of the property or item in a Dictionary
{{/each}}
```

## Alias

You can declare an alias for both `#` and `#each` keywords. By using the alias you can both close the tag with the alias and use the alias as first element in any expression to access the value like this:

**Example Alias**
```
{{#root.data AS rootInData}} {{rootInData.Property}} {{/rootInData}}
{{#each root.data AS rootInData}} {{rootInData.Property}} {{/rootInData}}
```
By suffixing the Path with "AS Name" you declare the Alias.

If you use an alias that name is also existing in the current object and you want do access the current object instead of the alias you can simply use the "." as first part of you expression.

# Partials
Partials are reusable templates within your template. You must declare a Partial before you can use it.
**Example Partial**
```
{{#declare NAME}}
Any Template {{code}} that will be executed in another scope
{{/declare}}
```

Then you can include it in any place below the declaration or within it.

**Example Partial Include**
```{{#include NAME}}```

You can also declare templates that includes them self

**Example Hierarchical Partial** 
```
{{#declare NAME}}
Any Template {{code}} that will be executed in another scope and includes
itself
{{#include NAME}}
{{/declare}}
```
You should always define a condition that stops the execution sometimes as the default level (can be modified) of maximum depth is 255.

**Example Hierarchical Partial with Condition** 
```
{{#declare NAME}}
Any Template {{code}} that will be executed in another scope and includes
itself and stops when a object is not present
{{#child}}
{{#include NAME}}
{{/child}}
{{/declare}}
```
