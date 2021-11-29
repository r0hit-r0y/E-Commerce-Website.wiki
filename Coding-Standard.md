# Coding Standard: (Python)

## Naming Conventions:
### Variable Name:
The name of the variable should be written in lowercase. The "lowercase with underscores" style
should be used for multiple word variables.

Example:

    price_of_the_shirt

    shirt_brand_name

Begin with "is/has/have" for a Boolean type variable. (If it's not essential, adopt a generic
naming scheme.)

    name_is_string = true

    Payment_is_done = true

### Constants Name:

Constants are normally written in all capital letters, with underscores between words, and are
specified at the module level.

Example:

    Total

    MAX_OVERFLOW

    CONST

**Method Name:**

The method name should be written in lower case. The "lowercase with underscores" style
should be used for multiple word variables.

Example:

    def show_homepage():

    print("Welcome to the homepage")

**Package and Module Names:**

The name of the package or module should be in lower case and brief. The "lowercase with
underscores" style should be used for multiple word variables.

**Class Name:**

The Pascal Casing convention should be used while naming classes.

Example:

    class MyOrder:

    ….order_payment  = 500


**Exception Name:**

Because exceptions should be treated as classes, the naming standard for classes applies. On the
another hand, you should name your exceptions with the suffix "Error" (if the exception actually is
an error).

**Indentation:**

Use four spaces for each degree of indentation.

Example:

    Def foo():
      
        Print(“Payment is done”)
 
        If is_true:

            Print(“true”)

        If is_false:
    
            Print(“false”)

    Print(“done”)
