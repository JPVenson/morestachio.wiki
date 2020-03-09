Morestachio has Build in support for variables. To create a variable you have to use the #var token.
Example:
`{{#var name = "test"}}`
this will create the variable name with the string value of "test".

You can use the variable in any expression and Formatter like an alias.
To overwrite a variable just set it again.
Example:
```
{{#var name = "test"}}
{{name}} <- test
{{#var name = 123}}
{{name}} <- 123
{{#var name = data.AnyValue}}
{{name}} <- whatever is in data.AnyValue
{{#var name = null}}
{{name}} <- the string representation of the null value

```
As variables are stored the same as an alias you can even overwrite them with the #var syntax.

Example:
```
{{#each Data.Values AS val}}
    {{val}} <- Value of val
    {{#var val = "test"}}
    {{val}} <- test
{{/each}}
```