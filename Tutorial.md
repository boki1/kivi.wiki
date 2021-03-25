Kivi Tutorial
=================

1. About the **source file**
     - Each file consists of function definitions only. Each function definition consists of a function name followed by a comma separated list of the function parameters. After that there is a colon (`:`) and an expression.

     ```c
     sum a, b:
         return a + b;
     ``` 

     ```c
     gcd a, b:
     {
         auto t = 0;
         while b <> 0:
         {
             t = b;
             b = a % b;
             a = t;
         }
         return b;
     }
     ``` 

     ```c
     foo a, b:
         return a + b;
     ``` 

2. About the **if-statement**
    - The conditional statement matches the following pattern
     ```c
     if expression:
         statement
     ```
    - There is no `else` statement currently available.

3. About the **while-statement**
    - The loop statement matches the following pattern
     ```c
     while expression:
         statement
     ```
    - There is no `for` or `do-while` loop currently available.

4. About the **variables**
    - Variables cannot be declared. They have to be assigned a value initially. A variable definition looks this way
    ```c
    auto i = 0;
    ```

5. About the **statement**
    - A construct is considered to be a statement if it matches any of the following cases:
         * It matches the syntax of any control flow statement (check above).
         * An expression followed by a semicolon.
         * It matches the syntax of a **return statement**: `return expression;`
         * It is the **compound statement**: `{ statement }`
         * It is the **empty statement**.

6. About the **expression**
    - As an expression are considered the following structures:
         * Any arithmetic operation (addition, subtraction, multiplication, division, modulo division).
         * Any comparison operation (equality).
         * Any unary operation (negation)
         * A function call