One of the major focuses during the development was the ability to integrate with other .NET languages. You can see how that's possible from within TaffyScript (TS) by creating imports. But even more importantly is being able to use TaffyScript assemblies from within C# and other .NET languages.

# Loading a Library

## Setting Up
The first thing you must do is add the TaffyScript.Bcl nuget package into your project. This will add the two most important libraries: TaffyScript and TaffyScrtip.Bcl. The Bcl is only there for the TaffyScript projects, while the TaffyScript library contains all of the code needed to interact with TaffyScript objects.

## Referencing a TaffyScript Library
The first way to interact with TaffyScript is to reference the library directly. However, just referencing it isn't enough. You actually have to initialize it. In every TS library there is a special object that contains the proper initialization code. This object will be in a namespace that shares a name with the assembly and it's type will be [AssmblyName]\_Initializer. It will only have one method, Initialize. Call that, and now you'll be ready to interact with TS. For example, here is how to load the BCL:
```cs
TaffyScript.BCL.TaffyScript_BCL_Initializer.Initialize();
```

## Loading a TaffyScript Library at Runtime
The second wat to interact with TaffyScript is to load a TS assembly at runtime. This way is recommended for things like mods and plugins (some of the major targets of the language). Inside of the TaffyScript assembly, there is a type called TaffyScriptLoader that will load an assembly in for you. Use it like so:
```cs
using TaffyScript;

//Inside a method
TaffyScriptLoader.Load(pathToAssembly);
```

As you can see, both methods are extremely simple.

# Using TaffyScript

On the other hand, there are a number of hoops to jump through in order to actually use the TS code. Here are some short examples showing you how to use various language constructs:

## Wrapping a TsInstance
Suppose we have the following object:
```cs
object obj_person {
    event create {
        name = "Chris";
    }
}
```

To create an easy to use version of that in C#, we can write a simple wrapper:
```cs
using TaffyScript;

namespace TaffyScript.Example 
{
    public class Person
    {
        private TsInstance _source;

        public string Name 
        {
            get { return _source["name"].GetString(); }
            set { _source["name"] = (TsObject)value; }
        }

        public Person() 
        {
            _source = TsInstance.InstanceCreate("obj_person").GetInstance();
        }

        public Person(string name) 
        {
            _source = TsInstance.InstanceCreate("obj_person").GetInstance();
            Name = name;
        }
    }
}
```

As you can see, while it is still relatively easy, there is a decent amount of boilerplate code. Of course that's only to keep tidy api's with objects stored in C#. This won't be necessary for every object. But it for the long term objects, it's recommended,

## Calling a Script
Getting a script is a lot easier, but calling it can still be a bit annoying, because you have to create an array of TsObjects to call any script. However, if the script uses no arguments, you can pass in null as the value.

TaffyScript:
```cs
script trace {
    if(argument_count == 0) {
        show_debug_message("");
        exit;
    }
    var output = string(argument0);
    for(var i = 1; i < argument_count; i++) {
        output += ", " + string(argument[i]);
    }
    show_debug_message(output);
}
```

C#:
```cs
public void Trace(params TsObject[] args) 
{
    TsInstance.Scripts["trace"](args);
}

//OR

public void Trace(string arg1, int arg2, bool arg3) 
{
    TsInstance.Scripts["trace"](new[] { (TsObject)arg1, (TsObject)arg2, (TsObject)arg3 });
}
```

## Calling an Event
Because an event requires an object, much of the boilerplate is the same. Here I cut out most of it, since it's already been shown.

TaffyScript:
```cs
object greeting {
    event create {
        phrase = "Hello";
    }

    event speak {
        show_debug_message(phrase);
    }
}
```

C#:
```cs
public void Greet() 
{
    var inst = TsInstance.InstanceCreate("greeting").GetInstance();
    if(TsInstance.TryGetEvent("greeting", "speak", out var speak))
    {
        speak(inst);
    }
}
```
