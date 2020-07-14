Morestachio brings a number of predefined formatter that can be overwritten by simply setting a custom formatter with the same name. See https://github.com/JPVenson/morestachio/wiki/Formatter#formatter-framework for custom formatters.

## Class ObjectStringFormatter

FormatterName: null | ToString  
IsSourceAware: Yes  
Arguments: 
- source: `IFormattable`
- argument: `string` (Optional)  

Description:  
Formats an object that Implements `IFormattable` with or without the given `argument`
***


## Class EqualityFormatter

FormatterName: Equals  
IsSourceAware: Yes  
Arguments: 
 - source: `object`
 - target: `object` _(Optional)_

Description:  
Compares two objects on equality. 
***

FormatterName: Negate  
IsSourceAware: Yes  
Arguments: 
 - value: `bool`

Description:  
negates a boolean value 
***

FormatterName: And  
IsSourceAware: Yes  
Arguments: 
 - value: `bool`
 - other: `bool`

Description:  
compares two boolean with an `and` operator
***

FormatterName: Or  
IsSourceAware: Yes  
Arguments: 
 - value: `bool`
 - other: `bool`

Description:  
compares two boolean with an `or` operator
***

FormatterName: IsReferenceEquals  
IsSourceAware: Yes  
Arguments: 
 - source: `object`
 - target: `object`

Description:  
Compares both objects for referential equality
***

## Class Number

> All formatters that takes an object of type `Number` also accepts all build in c# Number types except for `BigInteger` as Morestachio contains a build in converter for those types to `Number`

FormatterName: Add  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Subtract  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Multiply  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Divide  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Modulo  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: ShiftLeft  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: ShiftRight  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: BiggerAs  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: SmallerAs  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Equals  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`

Description:  
Checks if both numbers are of the same type and then checks if both numbers represent the same numerical value
***
FormatterName: Same  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`

Description:  
Checks if both numbers represent the same numerical value
***
FormatterName: Abs  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`

Description:  
Gets the Absolute value
***

FormatterName: Negate  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
***

FormatterName: Log  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Max  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Min  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`
***
FormatterName: Pow  
IsSourceAware: Yes  
Arguments: 
- left: `Number`
- right: `Number`

Description:  
Gets this number power the times of the other number
***

