### Validation Rules
These are the things that are currently validated:

* The DocBlock should not be missing.
* The DocBlock description should not be empty.
* The DocBlock should have a `@since` tag.
* The `@since` tag should have a valid WordPress version (3 digits, Mu or Unknown).
* The number of `@param` tags should match the actual number of parameters.
* The `@param` description for each parameter should not be empty.
* The private or protected `@access` tag should not be missing for class methods and properties.
* The `@access` tag should be the same as the actual visibilty of the element.
* Class properties should have a `@var` tag.
* Hook names should not be concatenated.

### Warnings
Warnings are given when your code or documentation could be improved upon.

* The `@param` variable name for each parameter (variable) should be the same as the parameter.
* The `@return` tag should not use the value `void`. It should be omitted.
* Hook names should be succinct (i.e. not using object properties or array values).

