##Expressions

#Block
A code block starts with "begin" or "{" and ends with "end" or "}". Blocks only run the code within these two keywords.

Blocks are needed if more than one expression is needed. For instance: 

    while n < 2
        print n

Will run, but:

    while n < 2
        n = n + 1
        print n

will not run correctly.

    while n < 2
        begin
        n = n + 1
        print n
        end

will run correctly.

#Numbers 

Numbers are stored as 64bit (or 32 bit) integers. There are not decimals implemented yet. 

#Number Operations

Number operations are evaluated and the resulting calculation is pushed onto the stack for further use.
Order of operations must be denoted using parentheses. 

    (4*5)+2

and 

    4*5+2 

will not yield the same result.

#Booleans

Booleans are also stored as integers by the interpreter, and will yield 0 (false) or 1 (true) when running a piece of code.

#Boolean Operations

Like number operations, boolean operations order must be denoted with parentheses. 
And, or, not, and xor are all implemented in the interpreter.

#Number Equality

< > "equals?" all will yield true or false when evaluated with two numbers and can be used as evaluators in if and while expressions.

---More to come---
