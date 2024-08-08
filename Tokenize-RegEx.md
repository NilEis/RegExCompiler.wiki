For tokenization I created an enum of all possible tokens ([source](../blob/master/src/Parsing/Token.cs#L9-L18)):
| Token          | char/Example      | description                                   |
|----------------|-------------------|-----------------------------------------------|
| BracketOpen    | `(`               | opens a capture group                         |
| Element        | `a`               | any element                                   |
| BracketClose   | `)`               | closes a capture group                        |
| CharacterClass | `[az]` or `[^09]` | behaves like an element                       |
| Or             | `\|`              | captures either the element infront or behind |
| Any            | `.`               | captures any char                             |
| Append         | `a APPEND b`      | invisible in regex but can be inferred        |
| ZeroOrOnce     | `?`               | matches the element zero or exactly one time  |
| OneOrMore      | `+`               | matches an element one or more times          |
| Kleene         | `*`               | matches an element zero or more times         |
- for clarification of the given tokens refer to a regex tutorial


The tokenization itself happens in the [tokenizer](../blob/master/src/Parsing/Tokenizer.cs) class.
It starts by defining the list containing the tokens and then iterates over the input string. If the current character is directly applicable to a token, the corresponding token is appended to the list. However, if it is the start of a character class, the entire character class definition is consumed by the tokeniser and a CharacterClass token is appended to the list, otherwise an element token containing the specified character is appended to the list.

After the string has been iterated, it iterates over the whole list and inserts APPEND tokens if necessary.