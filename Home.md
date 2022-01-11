Welcome to the phpNotes wiki!

# This contains notes from PHP studies

1. A PHP script is executed on the server, and the plain HTML result is sent back to the browser.
2. In PHP, keywords (e.g. if, else, while, echo, etc.), classes, functions, and user-defined functions are not case-sensitive.
3. However; all variable names are case-sensitive!
4. Variables are "containers" for storing information.
5. In PHP, a variable starts with the $ sign, followed by the name of the variable.
6. Rules for PHP variables
    A variable starts with the $ sign, followed by the name of the variable
    A variable name must start with a letter or the underscore character
    A variable name cannot start with a number
    A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
    Variable names are case-sensitive ($age and $AGE are two different variables)
7. Remember that PHP variable names are case-sensitive!
8. PHP is a Loosely Typed Language - PHP automatically associates a data type to the variable, depending on its value. Since the data types are not set in a strict sense, you can do things like adding a string to an integer without causing an error.
9. PHP has three different variable scopes:
    local
    global
    static

10.A variable declared outside a function has a GLOBAL SCOPE and can only be accessed outside a function.

11.A variable declared within a function has a LOCAL SCOPE and can only be accessed within that function.

12.The global keyword is used to access a global variable from within a function. To do this, use the global keyword before the variables (inside the function).

13.PHP also stores all global variables in an array called $GLOBALS[index]. The index holds the name of the variable. This array is also accessible from within functions and can be used to update global variables directly.

14.Normally, when a function is completed/executed, all of its variables are deleted. However, sometimes we want a local variable NOT to be deleted. We need it for a further job. To do this, use the static keyword when you first declare the variable.




