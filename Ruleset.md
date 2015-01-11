**Note** In *italic* are the rules that are not implemented yet. Feel free to submit a PR if you implement any of them. #1

Functions

Level | Rule
------|-------
MAJOR | Function removed 3087dadb07af61334aeb2d0be3da5ce643a2231e
MAJOR | Function parameter mismatch
MINOR | Function added
PATCH | Function implementation changed

Classes

Level | Rule
------|-------
MAJOR | Class removed
MAJOR | Class public method removed
MAJOR | *Class protected method removed*
MAJOR | *Class public property removed*
MAJOR | *Class protected property removed*
MAJOR | Class public method parameter mismatch
MAJOR | *Class protected method parameter mismatch*
MAJOR | *New public constructor (does not match supertype)*
MAJOR | *New protected constructor (does not match supertype)*
MINOR | Class added
MINOR | Class public method added *(display a notice that the method may overlap)* (MAJOR when not final)
MINOR | *Class protected method added* *(display a notice that the method may overlap)* (MAJOR when not final)
MINOR | *Final class public method added*
MINOR | *Final class protected method added*
MINOR | *Class public property added*
MINOR | *Class protected property added*
MINOR | Class protected method parameter mismatch (MAJOR when not final)
MAJOR | Final class protected method removed
PATCH | Class public class method implementation changed
PATCH | Class *protected* class method implementation changed
PATCH | Class *private* class method implementation changed
PATCH | *Class private property added*
PATCH | *Class private property removed*
PATCH | *Class private method added*
PATCH | *Class private method removed*
PATCH | *Final class protected method added*
PATCH | *Class private method parameter mismatch*

? | Check docblock typehinting for intrinsic values

Interface

Level | Rule
------|-------
MAJOR | *Interface added*
MAJOR | *Interface removed*
MAJOR | *Interface method added*
MAJOR | *Interface method removed*
MAJOR | *Interface method parameter mismatch*