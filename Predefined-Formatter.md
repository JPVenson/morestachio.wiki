Morestachio brings a number of predefined formatter that can be overwritten by simply setting a custom formatter with the same name. 
See https://github.com/JPVenson/morestachio/wiki/Formatter#formatter-framework for custom formatters.



## Project: Morestachio
### class EqualityFormatter.cs
FormatterName: Equals 
Arguments:  
- source: [SourceObject]object  
- target: object  

Returns: bool  
Description:  
Checks if two objects are equal  
***



FormatterName: Negate 
Arguments:  
- value: [SourceObject]bool  

Returns: bool  
Description:  
Negates a Boolean value  
***



FormatterName: And 
Arguments:  
- value: [SourceObject]bool  
- other: bool  

Returns: bool  
Description:  
Returns true if all values are true  
***



FormatterName: And 
Arguments:  
- value: [SourceObject]bool  
- object[]: [RestParameter]params  

Returns: bool  
Description:  
Returns true if all values are true  
***



FormatterName: Or 
Arguments:  
- value: [SourceObject]bool  
- other: bool  

Returns: bool  
Description:  
Returns true any value is true  
***



FormatterName: Or 
Arguments:  
- value: [SourceObject]bool  
- object[]: [RestParameter]params  

Returns: bool  
Description:  
Returns true any value is true  
***



FormatterName: ReferenceEquals 
Arguments:  
- source: [SourceObject]object  
- target: object  

Returns: bool  
Description:  
Checks if two objects are the same  
***



### class NumberFormatter.cs
FormatterName: Add 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: int  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: int  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: int  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: int  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: int  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: int  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Int64  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Int64  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Int64  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int16  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Int32  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Int32  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Int32  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Int32  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Int32  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Int32  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Int64  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Int64  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Int64  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int32  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Int64  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Int64  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Int64  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Int64  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Int64  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Int64  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Int64  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Int64  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Int64  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Int64  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Decimal  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Decimal  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Decimal  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Decimal  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Decimal  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Double  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: Add 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Double  
Description:  
Adds two numbers  
***



FormatterName: Substract 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Double  
Description:  
Substracts the other number from the current number  
***



FormatterName: Divide 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Double  
Description:  
Devides the other number from the current number  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]Double  
- right: Int64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt16  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt32  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt16  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt32  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



FormatterName: BiggerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger as the other  
***



FormatterName: SmallerAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller as the other  
***



FormatterName: BiggerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is bigger or equal as the other  
***



FormatterName: SmallerOrEqualAs 
Arguments:  
- left: [SourceObject]UInt64  
- right: UInt64  

Returns: Boolean  
Description:  
Returns if ether the value is smaller or equal as the other  
***



### class Number.cs
FormatterName: Add 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Adds two numbers  
***



FormatterName: Subtract 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Subtracts two numbers  
***



FormatterName: Multiply 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Multiplies two numbers  
***



FormatterName: Divide 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Divides two numbers  
***



FormatterName: Modulo 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Modulo two numbers  
***



FormatterName: ShiftLeft 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Shift two numbers  
***



FormatterName: ShiftRight 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Shift two numbers  
***



FormatterName: BiggerAs 
Arguments:  
- left: Number  
- right: Number  

Returns: bool  
Description:  
Checks if the source number is bigger as the other number  
***



FormatterName: SmallerAs 
Arguments:  
- left: Number  
- right: Number  

Returns: bool  
Description:  
Checks if the source number is smaller as the other number  
***



FormatterName: Equals 
Arguments:  
- left: Number  
- right: Number  

Returns: bool  
Description:  
Checks if the two numbers are equal to each other  
***



FormatterName: Same 
Arguments:  
- left: Number  
- right: Number  

Returns: bool  
Description:  
Checks if the two numbers are the same  
***



FormatterName: Abs 
Arguments:  
- left: Number  

Returns: Number  
Description:  
Gets the Absolute value  
***



FormatterName: Round 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Rounds a double-precision floating-point value to a specified number of fractional digits.  
***



FormatterName: Negate 
Arguments:  
- left: Number  

Returns: Number  
Description:  
Negates the current value  
***



FormatterName: Log 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
  
***



FormatterName: Max 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Returns the bigger of the two numbers  
***



FormatterName: Min 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Returns the smaller of the two numbers  
***



FormatterName: Pow 
Arguments:  
- left: Number  
- right: Number  

Returns: Number  
Description:  
Gets this number power the times of the other number  
***



## Project: Morestachio.Linq
### class ListFormatter.cs
FormatterName: Take 
Arguments:  
- sourceCollection: IEnumerable<T>  
- arguments: int  

Returns: IEnumerable<T>  
Description:  
Takes the amount of items in argument  
***



FormatterName: Skip 
Arguments:  
- sourceCollection: IEnumerable<T>  
- arguments: int  

Returns: IEnumerable<T>  
Description:  
Skips the amount of items in argument  
***



FormatterName: OrderBy 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: IEnumerable<T>  
Description:  
Orders the list descending  
***



FormatterName: Distinct 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: IEnumerable  
Description:  
Filters duplicates from the list  
***



FormatterName: Reverse 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: IEnumerable  
Description:  
Reverses the order of all items in the list  
***



FormatterName: SequenceEqual 
Arguments:  
- sourceCollection: IEnumerable<T>  
- targetCollection: IEnumerable<T>  

Returns: bool  
Description:  
Checks for all items of both lists for equality  
***



FormatterName: DefaultIfEmpty 
Arguments:  
- sourceCollection: IEnumerable<T>  
- defaultValue: T  

Returns: IEnumerable<T>  
Description:  
If the source list is empty, the parameter will be returned instead  
***



FormatterName: First 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Selects the First item in the list  
***



FormatterName: FirstOrDefault 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Gets the first item in the list that matches the predicate  
***



FormatterName: Last 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Selects the Last item in the list  
***



FormatterName: LastOrDefault 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Gets the Last item in the list that matches the predicate  
***



FormatterName: Single 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Selects the only item in the list  
***



FormatterName: SingleOrDefault 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Gets the only item in the list that matches the predicate  
***



FormatterName: ElementAt 
Arguments:  
- sourceCollection: IEnumerable<T>  
- index: int  

Returns: T  
Description:  
Gets the item in the list on the position  
***



FormatterName: ElementAtOrDefault 
Arguments:  
- sourceCollection: IEnumerable<T>  
- index: int  

Returns: T  
Description:  
Gets the item in the list on the position  
***



FormatterName: Range 
Arguments:  
- start: int  
- count: int  

Returns: IEnumerable<int>  
Description:  
Generates a list of numbers  
***



FormatterName: Repeat 
Arguments:  
- element: T  
- count: int  

Returns: IEnumerable<T>  
Description:  
Creates a list of the given item  
***



FormatterName: Any 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: bool  
Description:  
returns if there are any elements in the collection  
***



FormatterName: Count 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: decimal  
Description:  
Gets the count of the list  
***



FormatterName: Contains 
Arguments:  
- sourceCollection: IEnumerable<T>  
- arguments: T  

Returns: bool  
Description:  
Searches in the list for that the argument  
***



FormatterName: Aggregate 
Arguments:  
- sourceCollection: IEnumerable<T>  
- function: string  
- member: string  

Returns: object  
Description:  
Aggregate all items in the list  
***



FormatterName: sum 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Aggreates the property in the argument and returns it  
***



FormatterName: min 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Called on a list of numbers it returns the smallest  
***



FormatterName: max 
Arguments:  
- sourceCollection: IEnumerable<T>  

Returns: T  
Description:  
Called on a list of numbers it returns the biggest  
***



FormatterName: Cast 
Arguments:  
- sourceCollection: IEnumerable<T>  
- type: string  

Returns: IQueryable  
Description:  
casts all elements in the collection into another type  
***



FormatterName: Partition 
Arguments:  
- source: IEnumerable<T>  
- size: decimal  

Returns: IEnumerable<List<T>>  
Description:  
Splits the source into a list of lists equals the size of size  
***



