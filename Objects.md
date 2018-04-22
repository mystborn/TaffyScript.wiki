# Objects

TaffyScript isn't really a traditional Object-Oriented programming language, but it does have support for an object construct.

When defining an object, you don't give it any member variables. Instead you give it instance scripts, or `events`.

```cs
object obj_name {
    event create {
        name = "Chris";
    }
}
```

In order to create a new object type, you start with `object` followed by the object name. Personally, I follow a Gamemaker inspired naming scheme and prefix all objects with obj_ or par_ in order to avoid naming conflicts, but it is not necessary.

## Events

In order to delcare an event, you start with `event` followed by the event name. If you assign any variable inside of an event that isn't a local variable (i.e. it wasn't created with `var`), it will be assigned to that instance. In addition, any global scripts called from the event can write new variables or read existing ones from the object in the same fashion.

There are two special event names in TaffyScript, `create` and `destroy`. When you create or destroy an object, the respective event will be called.

Events can take parameters and return values in the same way as a script. It also has access to the argument array if desired.

When inside of the object definition, you can call any event like a script. Outside of the object, you can call an event by accessing it from the object:
```cs
object obj_event_example {
    event public() {
        private(); //Calls a defined event directly
    }

    event private() {
        show_debug_message("Called private event");
    }
}

script main {
    var example = new obj_event_example();
    example.public(); //Calls an event via access.
}
```

## Creation and Destruction

In order to create an instance of an object, you can use the `new` keyword, followed by the object name, followed by a set of parentheses containing the arguments to be passed into the instances create event. To destroy an instance, just call the destroy event. Even if the instance hasn't defined a destroy event, it will still destroy the instance.
```cs
object obj_name {
    event create(my_name) {
        name = my_name;
    }
}

script main {
    var obj = new obj_name("Alexander Hamilton"); //Create an instance of obj_name
    obj.destroy(); //destroy the instance.
}
```

There are also two functions in TaffyScript Base Class Library (BCL) that deal with the creation and destruction of objects. To create an instance of an object, call `instance_create(object_name, ..args)` where object_name is the name of the object to create, and args is an optional parameter that should be the arguments to pass to the create event. Similarly, call `instance_destroy(instance)` to destroy a created instance. Please note that `instance_create` is not as efficient as just using `new`, so it should only be used when the type of the object is not known.

## Accessing Instance Variables

There are two ways to access variables on an instance. You can directly access it using a dot. Using our earlier example:
```cs
var inst = instance_create(obj_name);
var name = inst.name; //Read
inst.name = "Bob"; //Write
```

Alternatively, you can gain access to all instance variables using the `with` construct.
```cs
var inst = instance_create(obj_name);
with(inst) {
    show_debug_message(name); //Read
    name = "Bob"; //Write
}
```

## Scope

The variable returned from instance_create is not the actual instance. Instead, it is an id used to access the object. When the current scope ends, the id will be made available for garbage collection, but the actual instance will live on in memory. Make sure you call `.destroy` or `instance_destroy` on unneeded instances, or else you will suffer from a memory leak.