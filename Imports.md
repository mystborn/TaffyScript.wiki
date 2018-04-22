TaffyScript is a tiny language with a tiny Base Class Library (BCL). If this was all there was to it, there would be no reason to use it other than for fun or maybe to learn how to write a compiler. Fortunately, that's not all there is to the language. One of the biggest helpers is the ability to import C# methods and call them from TaffyScript projects. Here is the syntax for doing so:

```cs
import [DeclaringType].[MethodName]([ParameterTypes]) as [ImportName];
```

Start with the keyword `import`, then write the c# Type that declares the method, then the actual method name. Next you write the parameter type (more on this later) of the overload you'd like to import. Finally, you must write `as` and then the name you can use to call the method in your TaffyScript project. For a real example, this is how the BCL implements show_debug_message:

```cs
import Console.WriteLine(object) as show_debug_message;
```

There are a few constraints on what methods you can import. First, you can only import static methods. C# understand what an object in TaffyScript is, but TaffyScript has no concept of an object in C#, so there would be no way to call instance methods. Second, only a few types can be used as a parameter:
* bool
* byte
* sbyte
* short
* ushort
* int
* uint
* long
* ulong
* float
* double
* char
* string
* array1d or array (TsObject[])
* array2d (TsObject[][])
* object (either a TsObject or a plain old object)
* instance (a TsInstance)

From the C# side of things, if you'd like to write a method that will interface with TaffyScript, just make sure it only has those types in it's method signature. In addition, it must return one of thos type or have no return type (void).

If you'd like to write a function that uses a variable number of arguments, things get a bit more tricky. First, you must make sure to get the TaffyScript library from nuget. Next, your method signature _must_ look like this:

```cs
using TaffyScript;

[WeakMethod]
public static TsObject MethodName(TsInstance inst, TsObject[] args) 
{
    //Insert code here.
}
```

It can have different names for the parameters. In addition, if you want it to have a variable number of args from c# as well, you can insert `params` before `TsObject[] args`.

Any method with the WeakMethod attribute will be called directly instead of being wrapped in a special TaffyScript method, but they have to have that method signature. But that does give the method direct access to the arguments passed into it. As an example, here is a method that writes all arguments to the console:

```cs
[WeakMethod]
public static TsObject WriteAll(TsInstance inst, TsObject[] args) 
{
    foreach(var arg in args)
    {
        Console.WriteLine(args);
    }
}
```

In addition, it gives the method access to the calling TaffyScript instance if needed. If the script was called outside of an instance, the inst parameter will be null.

The ability to import C style functions is planned.