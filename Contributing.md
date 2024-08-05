These are the guidelines for contributing. Follow this or your pull request will be denied.

Also, if your name is Catamapp, your PR is getting closed. Sorry. I don't make the rules. (I actually do but uhhhhhhhh)
# Common Sense
![Common Sense](https://i.imgur.com/1NOv0Sr.png)  
Catamapp can't follow this. That's why he's banned.
# Code
## Spelling
Use American English. Shortening variable names is okay if it's obvious enough what it means.
## Functions
Avoid having over 7 parameters. They should be statically typed, like this:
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
    return string[0] == letter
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

## Spacing
Not following these rules will instantly get your pull request rejected.
### Indents
Use tabs.   ***NEVER*** use spaces. Please.
### Oneliners
Don't do it. It makes code incredibly hard to read.

## Size
A single line shouldn't be more than 95 characters. If a line gets too long you can split it up into multiple, like so:
```gdscript
func add_member(name: String, species: data.Species, likes: Array,
                netural: Array, dislikes: Array, traits: Array):
    bla bla bla
```
## Globals
`data.gd` is the script that has all of the information about items, however it also contains enums (like for species and gender) and variables that need to be used in multiple scripts (such as teams and members). To get something from there, just use `data.variable` or for enums `data.Enum.ENUM`. You can also add functions there. Just call them like `data.func()`.

# Other
## Art
Talk to @markverb1 about this on [Discord](https://discord.gg/s555fTCd47) for more information.
Pixel art is done with the light source on the top left and with the [Jehkoba64](https://lospec.com/palette-list/jehkoba64) color palette. Use 32x32 for items and 32x16 for guns. Guns should be rotated 45deg for the item preview, which is in 32x32. Use Aseprite. Follow [these guidelines](https://pixeljoint.com/forum/forum_posts.asp?TID=11299).
## UI Design
You are not allowed to do it. :trollface:
## Folders
I dunno. Do whatever. The current organization is just by filetype. (images go in root/images, fonts in root/fonts, etc etc).