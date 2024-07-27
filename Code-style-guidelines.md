These are the guidelines for code style. Follow this or your pull request will be denied.
## Spelling
Use American English. Shortening variable names is okay if it's obvious enough what it means.
## Functions
Avoid having over 3-5 parameters. They should be statically typed, like this:
```gdscript
func func_name(name: String, select: bool = false):
blah()
```