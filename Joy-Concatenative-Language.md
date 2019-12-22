In Joy's syntax, composition of functions is simply concatenation of the text of the functions. For this reason, Joy can be referred to as a ConcatenativeLanguage.

## Concatenative Language

A valid program in a concatenative language can be split along any (atomically) syntactic boundary to produce two equally valid programs. Likewise, any two valid programs may be concatenated to form another valid program. Note that a 'valid program' in this sense only requires that it parse and possess meaningful semantics according to its standard interpreter or compiler, not that it avoids crashing horribly.
In short, concatenative languages behave in a way which looks imperative (like C or Perl), but can be reasoned about in a functional manner (like ML or Haskell).

Examples of concatenative languages:

* JoyLanguage
* FactorLanguage
* FalseLanguage
* ForthLanguage (subset)
* cK language
* Exuberance language
* L language
* PostScriptLanguage?
* XY language
* TecoEditor
* BrainfuckLanguage
* OmLanguage

Such languages usually have a parameter stack, to avoid named local variables, and often use PostfixNotation.