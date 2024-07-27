These are the guidelines for code style. Follow this or your pull request will be denied.
## Spelling
Use American English. Shortening variable names is okay if it's obvious enough what it means.
## Functions
Avoid having over 3-5 parameters. They should be statically typed, like this:
```gdscript
func func_name(name: String, select: bool = false):
    return "whatever"
```
### Returns
DO NOT DO THIS!!!!!
```gdscript
func first_letter_is(string: String, letter: String):
    if string[0] == letter:
        return true
    if string[0] != letter:
        return false
```
Do this instead:
```gdscript
func first_letter_is(string: String, letter: String):
    return string[0] == letter:
```
I'm looking at you Catamapp.

## Variables
### Nodes
To reference nodes, always use this structure:
```gdscript
@export var node: Node
```
Change Node with the type that you need to reference. Go to the inspector to modify the variable.
### Other
Statically type when possible:
```gdscript
var nice: bool = true
var stupidity: float = 100
```
If for example a variable must be an array but somebody tries to set it to a string then that stops it from happening.

# More coming soon