joycpp is an, as yet, incomplete implementation of the Joy programming language as an interactive command line interpreter.

joycpp eschews the usual linked list implementation in favour of a stack of tokens and associative array dictionaries of functions that operate on that stack - this approach obviates the need for a garbage collector present in linked list implementations.

At the moment the dictionaries consist of: 
+ Joy Context Free Grammar functions written in C++
+ Joy Regular Grammars functions written in C++
+ Joy Regular Grammars written in Joy
+ Joy user functions written in Joy.
+ Environment utility commands.

Commands:

- `SYSDEF` print the Joy language functions written in C++
- `JOYDEF` print the Joy language functions written in Joy
- `USERDEF` print the user Joy functions written in Joy
- `DEFINE` start a user Joy function(s) definition block
- ` ; ` end a function definition
- ` . ` end a function definition block

Example:

```
DEFINE
square  ==  dup * ;
cube    ==  dup dup * * .
```

The interactive interpreter uses colours to help the user know whether they are interacting, defining, list building, set building, etc.

Colours:

- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `errors`
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `stack dump`
- ![#39FF14](https://placehold.it/15/39FF14/000000?text=+) `building a list`
- ![#FFCD02](https://placehold.it/15/FFCD02/000000?text=+) `function dictionary dump`
- ![#FFFC00](https://placehold.it/15/FFFC00/000000?text=+) `building a function definition`
- ![#CACCCE](https://placehold.it/15/CACCCE/000000?text=+) `messages`
- ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+) `interactive mode`

