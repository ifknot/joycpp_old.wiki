Joy uses quite an old (ALGOL 60) approach to types, and aggregates - stropping.

When applied to computer languages, _stropping_ refers to the method used to mark letter sequences as having a special property (most often being a keyword or certain type of variable).

Joy, for instance, uses the single opening quote mark ' to indicate a character type e.g. 'A '! '3 - Joy has several stropping convnentions for types: char ', string "", set {}, list [], quotation []. 

As well as increasing the set of identifiers available, stropping allows for a much more efficient lexical pre-pass (commonly called 'line reconstruction') before parsing, virtually eliminating the need for a complex lexer.