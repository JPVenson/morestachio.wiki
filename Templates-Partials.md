#Template Partials

You can define an block of Morestachio code with `{{#DECLARE name}} ... {{/DECLARE}}` and insert this code everywhere with `{{#Include Name}}`.

While you are in an Partial you can access the `$recusion` variable to determine how deeply nested you currently are.

It is also possible to create recusive partials by including the partial in itself:
Example:
```
{{#DELCARE PartialName}}
   {{$recursion}}
   {{#IF $recursion.LessThen(10)}}
      {{#INCLUDE PartialName}}
   {{/rec}}
{{/DECLARE}}
{{#INCLUDE PartialName}}
```

The maximum level of recursion is limited and can be set by the `ParserOptions.PartialStackSize` (Default is 255). Do control what happens when the limit is reached you can choose to ether throw an exception or just stop the nested execution and continue with the next element in order. This is set by `ParserOptions.StackOverflowBehavior` (Default is `PartialStackOverflowBehavior.FailWithException`).

It is also possible to supply external templates as partials for your template or entierly provider your own, as partials can be managed by the `ParserOptions.PartialsStore`. This is optional and the property can also be null.

### Include With

The `#Include` tag also has an option for setting the context that should be used to render the partial with. By setting the _WITH_ option you can supply an expression that will be used.
Example

```
{{data.sub.value}} <-- there is an property path at the current level
{{#DELCARE PartialName}}

{{/DECLARE}}
{{#INCLUDE PartialName WITH data.sub}} <-- this sets the contect of the partial to data.sub. this is essentially the same as writing:

{{#data.sub}}
   {{#INCLUDE PartialName}}
{{/data.sub}}
```