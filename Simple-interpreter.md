[Simple interpreter by Peter Oslon](http://www.codeproject.com/Articles/345888/How-to-write-a-simple-interpreter-in-JavaScript)

###Background
[Compiler](https://en.wikipedia.org/wiki/Compiler) a program which transforms a source code written in one language to another.  
[Interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)) a program that execute scripts without compiling into a assembly code.  
[Transpiler](https://en.wikipedia.org/wiki/Source-to-source_compiler) translates between high level languages.  
[Decompiler](https://en.wikipedia.org/wiki/Interpreter_(computing)) translates from low level languages to high level languages.  
[Compiler-compiler](https://en.wikipedia.org/wiki/Compiler-compiler) creates a parser or interpreter or compiler.  
[Lexer](https://en.wikipedia.org/wiki/Lexical_analysis) converts a sequence of characters into a sequence of tokens (strings with "identified" meaning)  
[Parser](https://en.wikipedia.org/wiki/Parsing#Computer_languages) takes input data and build a data structer    

### [The lexer](http://codepen.io/omidreyhani/pen/YqNdYN)

The precedence operator parser (is a (bottom up parsing)[https://en.wikipedia.org/wiki/Bottom-up_parsing]) which backtrack or shift reduce the input compare to Top down that the overall structure is guessed beforehand.
