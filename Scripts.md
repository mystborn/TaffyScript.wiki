Scripts are the bread and butter of TaffyScript. A script is just another name for a function or method.

## Defining a Script

To define a script, start with `script` then the script name. Then inside of a block, write the code! Example:
```cs
script scr_example {
    show_debug_message("I'm in a script!");
}
```

I tend to follow a Gamemaker like convention for naming scripts by prefixing them with `scr_` in order to avoid naming conflicts, but it isn't necessary to do so.

## Arguments

To access the arguments passed into a script, there are two methods. You can write `argument` followed by a number with no space in between them (i.e. argument0, argument10, etc). Alternatively you can access the arguments like an array like so: `argument[0]`. This allows you to use a variable to access an argument, which can be useful when looping through all of the arguments.

## Calling a script

You can call a script by writing it's name, followed by `(`, writing a comma seperated argument list, then ending with `)`. For example:
```cs
script_without_args();
script_with_args("hello", "world", 10);
```

## Return Values
You can return a value from a script by using the `return` keyword followed by the value to return. Note that you must provde a return value. If you just want to quit the script early, you can use the `exit` keyword.

By default, all scripts return the value `undefined`. If you want to make sure the script returned something, you can use the function `is_undefined(value)` to check.