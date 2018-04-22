In TaffyScript there are 3 types of variables: local, global, and instance.

## Local

To declare a local variable, just write `var` and then the variable name. For example:
```cs
var name;
name = "Chris";
var age = 20;
```

You can declare multiple local variables on the same line by seperating each name by a comma:

```cs
var name, age;
var eye_color = "blue", hobby = "programming";
var computer_on = true, drink, dinner;
```

As you can see, we can mix assigning and just declaring a variable on the same line.

A local variable can only be accessed within the current scope. After the scope exits, the variable is gone forever.

## Instance

When declaring instance variables, you must assign a value to the variable. Each declaration must be a seperate statement, and therefore can be seperated by semicolons or any amount of whitespace.

```cs
event create {
    name = "Chris";
    age = 20;
}
```

These variables can only be accessed by the object instance.

## Global

In TaffyScript, you can access global variables by prefixing the variable name with `global.`. For example:

```cs
global.name = "Chris";
show_debug_message(global.name);
```

These variables can be accessed from anywhere.