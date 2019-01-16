## Commit Guidelines

## Code Conventions

* Indent the C code with 4 spaces.
* Use /* */ comments in the C code.
* The limit on the length of lines is 80 columns and this is a strongly
  preferred limit, unless exceeding 80 columns significantly increases 
  readability. However, never break user-visible strings such as `printf`
  messages.
* Placing Braces
  1. Put the opening brace last on the line except namely functions. 
  2. Put the closing brace first except in the cases where it is followed by a
  continuation of the same statement, ie a while in a do-statement or an else
  in an if-statement.
  3. Do not unnecessarily use braces where a single statement will do except 
  that only one branch of a conditional statement is a single statement.
  
  E.g.:

```
int function(int x)
{
    if (condition) {
        do a;
        do b;
    }

    do {
        do c;
        do d;
    } while (condition);

    if (condition)
        do e;

    if (condition) {
        do f;
        do g;
    } else {
        do h;
    }
}
```

* Spaces
  1. Use a space after control-flow keywords: `if, switch, case, for, do, while`
  2. Use a space after each comma.
  3. Use spaces around most binary and ternary operators but no space
  after unary operators.
  4. Avoid trailing whitespace.
  
* Don't hide pointers with `typedef`. Bad example:

```
typedef struct foo * foo;
```

* As a general rule of thumb, follow the same coding style as the surrounding
  code.

## Programming Best Practices

