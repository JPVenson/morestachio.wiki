With Morestachio you can directly write certain number types into the template.
Since version 3.0 morestachio has support for following numbers:
- long: {{100**L**}} or simply any number that is bigger as an int {{10000000000}}
- int: {{100}} any number smaller then an long
- ulong {{100**UL**}}
- uint {{100**U**}}
- float {{100**F**}} or {{100.0**F**}}
- double {{100**D**}} or {{1000.0}} default number

any literal is case-insensitive.

You can ether write them as the root of an value like ```{{123.123.()}}``` or as an argument ```{{Path.To.Format(123)}}```