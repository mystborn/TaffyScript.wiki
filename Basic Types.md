# Basic Types

In TaffyScript, there are very few built in types. The ones that exist are as follows:
* Number (float)
* String
* 1-Dimensional Array
* 2-Dimensional Array
* Delegate

## Numbers

Number constants can be any numerical value with or without a decimal point (i.e. 13354 or 60.6). In addition, you can use the following two hex styles:
* Prefix with 0x - 0xFFFF00
* Prefix with ? - ?FFFF00

## Strings

String constants can be any character in between single or double qoutes. There is no difference between the two. You can add a newline character by using \n.

## Arrays

In order to create an array, just assign a variable to an index like so:

```cs
array1[0] = "I'm in an array!";
array2[0, 0] = "I'm in a 2-Dimensional array!";
```
You can also create a 1D array in the following ways:
* `var arr = array_create(5)`
* `var arr = [0, 1, 2, 3];`


## Bools

There is no built-in value for true and false, but there are keywords for it. The keyword true is equal to 1 and the keyword false is equal to 0. However, any numeric value that is greater than .5 evaluates to true, and vice versa for false. This seems like a strange method, and that's because it is. This just happens to be the method Gamemaker uses to determine truthiness, and so that's what TaffyScript uses as well, in an effort to not break backwords-compatability.

## Delegates

A delegate is a script-like object. It can be called like a script, passed as a script argument, and be returned from scripts. To create a delegate, assign a variable to a script name:
```cs
script test {
    show_debug_message("hello");
}
script main {
    var delegate = test;
    delegate();
}
```

You can create a delegate from an instance script as well:
```cs
object obj_test {
    test {
        show_debug_message("hello");
    }
}

script main {
    var obj = new obj_test();
    var delegate = obj.test;
    delegate();
    obj.destroy();
}
```
Be careful when doing this. If the instance that the script was obtained from is destroyed, the program will throw an exception.

Currently there is no method for creating anonymous functions, but a solution is being worked on.