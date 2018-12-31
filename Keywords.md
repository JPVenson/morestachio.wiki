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
# Each / Every
you can iterate collections with `{{#each path}}` or enumerate objects with `{{#every path}}`
**Example Each**
```
{{#each root.collection}}
{{prop.a.b}}
{{/each root.collection}}
```
**Example Every**
```
{{#every root.object}}
{{Key}} <-Emits the name/key of the property or Key of IDictionary<string,object> respectively
{{Value}} <-Emits the value of the property or item in a Dictionary
{{/every root.object}}
```
