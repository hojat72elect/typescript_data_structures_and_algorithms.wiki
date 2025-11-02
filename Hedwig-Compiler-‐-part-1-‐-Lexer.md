October 30th - 2025

## Lexer

I completed the first iteration of the lexer. At this point, it has a passable performance and has enough features for tokenizing a simple JS source code.
Here is a list of the stuff that our lexer can do at this point: 

1. Complete Token Types: Handles all major JavaScript token types including `keywords`, `identifiers`, `literals`, `operators`, and `punctuations`.
2. String Handling: Supports both `single and double quoted strings` with escape sequences. It also has a basic support of `Template Strings`.
3. Comments (both single line and multi line comments).
4. Error Resilience: Continues tokenization even when encountering unknown characters.


And these are the stuff that I need to remember in future iterations of this lexer: 

- [ ] Regular Expression.
- [ ] Template String Recursive Tokenization.
- [ ] Unicode Support.

At this point I am still trying to read more books and articles to understand a compiler better. But I believe this can be a good starting point for the frontend of our compiler. 

**Thanks for your attention**

Hojat Ghasemi

 

