> Please note: Operator formatters are still considered an Experimental feature. That means that there are possible some bugs present that are not covered by any test

Operators are considered a special kind of formatters. They are not invoked via the `Path.Formatter()` syntax but instead uses special characters. You have to *implement* operators by yourself. A list of predefined operators can be found in the list of all Formatters: https://github.com/JPVenson/morestachio/wiki/Predefined-Formatter 

To define a custom operator you have to create a formatter function that declares the `MorestachioOperatorAttribute` and set the desired operator enum. The Enum values are then translated in the template to the corresponding operator char/s, like `OperatorTypes.Add` can be invoked by calling `{{Data + Data}}` in your template.  

Note: Currently only Binary operators are implemented so an operator formatter must take two arguments and _can_ return a new value.

Operators follow the Left-To-Right logic. That means that an chained operator like this `{{A + B + C}}` will be executed as follows:
- Get value from A -> AVal
- Get value from B -> BVal
- AVal + BVal = ABVal
- Get value from C -> CVal
- ABVal + CVal

To encase certain operators you can also use brackets in your expressions like this:: `{{A + (B + C)}}`. This will be executed as follows:
- Get value from A -> AVal
- Get Arguments for ():
  - Get value from B -> BVal
  - Get value from C -> CVal
  - BVal + CVal -> BCVal
  - Call Self with BCVal -> SelfVal
- AVal + SelfVal
