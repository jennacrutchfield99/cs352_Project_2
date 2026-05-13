# CS 352 PROJECT 2: A Lexical Analyzer

Wyatt Belcher and Jenna Crutchfield 

 Due: 5:00PM Friday, April 10th

 Submission date: April 10th, 2026

 ## Description:
 This project implements a lexical analyzer (tokenizer) in C. The program reads an input file containing source-like expressions and breaks the text into individual tokens (lexemes). Each token is then classified into a specific type such as integer literals, operators, or punctuation symbols.

The tokenizer processes the input line by line, ignoring whitespace, and identifies both single-character operators (e.g., +, -, *) and multi-character operators (e.g., <=, >=, ==, !=).

For each valid token, the program outputs:

- The lexeme (actual text)
- Its classification (token type)

If an invalid token is encountered, the program reports a lexical error.


### Usage: 
In a terminal, type in this order,
1. Compile the program

```
gcc -Wall tokenizer.c -o tokenizer
```
2. Run the program
```
./tokenizer [input file] [output file]
```
Example:
```
./tokenizer unix_input.txt output.txt
```
3. View the output
```
cat output.txt
```
or
```
less output.txt
```

