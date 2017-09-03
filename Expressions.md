# Expressions

Every time a piece of one2one code is run, the parser defined in parser.cpp creates an Abstract Syntax Tree of expressions.

## Block
A code block starts with "begin" or "{" and ends with "end" or "}". Blocks only run the code within these two keywords.

Blocks are needed if more than one expression is needed. For instance:

    while n < 2
        print n

will run, but:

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

## Numbers

Numbers are stored as 64bit (or 32 bit) integers. There are not decimals implemented yet.

## Number Operations

Number operations are evaluated and the resulting calculation is pushed onto the stack for further use.
Order of operations must be denoted using parentheses.

    (4*5)+2

and

    4*5+2

will not yield the same result.

## Booleans

Booleans are also stored as integers by the interpreter, and will yield 0 (false) or 1 (true) when running a piece of code.

## Boolean Operations

Like number operations, boolean operations order must be denoted with parentheses.
And, or, not, and xor are all implemented in the interpreter.

## Number Equality

< > "equals?" all will yield true or false when evaluated with two numbers and can be used as evaluators in if and while expressions.

## Setting and Calling Variables

Variables are represented as a single alphabetical character. Some examples for setting variables:

    a = 3
    b = (8 *  3) + 4
    c = true
    d = true and (true xor false)
    e = 7 > 0

Calling variables is the same as it is in any other language:

    f = a + b
    g = d

If a variable is called and the variable hasn't already been assigned, it will be added to the environment. If the variable is called again, an error will be thrown.

    a #adds a to the environment
    a + 4 #yields an error
    a = 8 #runs correctly

#If Statements

If statements in one2one are similar to if statements in any other language. However, one2one doesn't include else if (elif) or else statements.
Here's a simple workaround:

    a = true
    b = 3
    if a
      print 1
    #else
    if not a
      begin
      #else if
      if b equals? 3
        print 1
      #else
      if not (b equals? 3)
        print 0

## For Loops

For statements follow the typical format for for statements in other languages. However, "each", "from", "to" are ignored by the parser and are pure syntactic sugar.

The for statements below describe the same statement and will parse and interpret correctly.

     for each i from 2 to 5 { <some statement> }
     for i 2 5 { <some statement> }

## While Loops

While statements follow the typical format from other languages.

Ex:

    n = 0
    while n < 3
      ++n

## Procedures

Procedures, like variables are represented by a single letter. A typical procedure is defined like so:

     function a(b)
      b

Calling a procedure is different than most languages.

    run a(1)

Correctly calls the above procedure.

Procedure calls can be used in any statement as a number.

For instance:

    c = (run a(2)) + (run a(3))
    print c

will print 5.

## Print

Print statements are the same as any other language. Ex:

    print 3

## Increments

Increment statements will increment a variable by exactly one each time it's called. Unlike other languages, the value of the variable cannot be determined and then incremented.

Ex:

    a = 1
    ++a
    print a #will yield 2

     #equivalent to b++
     b = 1
     b #yields current value
     ++b #yields 2
