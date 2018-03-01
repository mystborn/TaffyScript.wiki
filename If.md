An if statement allows you to perform an action if a certain condition is met. An if statement takes the following form:

```cs
if(condition) <statement>
```

If the condition is met, the body is executed. If you want something to happen if the condition _isn't_ met, then you can add an `else` to end of the if block like so:
```cs
if(condition) <statement> else <statement>
```

For example:

```cs
if(i == 0)
    zero = true;
else
    zero = false;

if(name == "Chris") {
    show_debug_message("Hello, Chris");
} else if(name == "Bob") {
    show_debug_message("Hello, Bob");
} else {
    show_debug_message("Who are you?");
}
```