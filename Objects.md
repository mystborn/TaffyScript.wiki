# Objects

TaffyScript isn't really an Object-Oriented programming language, but it does have support for an object construct. 

When defining an object, you don't give it any member variables or scripts. The only thing that an object defines are "Events". Events are a special type of function that take no parameters and aren't called directly. You can define an object like so:

```cs
object obj_name {
    event create {
        name = "Chris";
    }
}
```

In order to create a new object type, you start with `object` followed by the object name. Personally, I follow a Gamemaker inspired naming scheme and prefix all objects with obj_ or par_ in order to avoid naming conflicts, but it is not necessary.

## Events

In order to delcare an event, you start with `event` followed by the event name. If you assign any variable inside of an event that isn't a local variable (i.e. it wasn't created with `var`), it will be assigned to that instance. In addition, any scripts called from the event can write new variables or read existing ones from the object in the same fashion.


There are two special event names in TaffyScript, `create` and `destroy`. When you create or destroy an object, the respective event will be called.

## Creation and Destruction

There are two functions in TaffyScript Base Class Library (BCL) that deal with the creation and destruction of objects. To create an instance of an object, call `instance_create(object)` where object is the name of the object to create. Similarly, call `instance_destroy(instance)` to destroy a created instance.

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

The variable returned from instance_create is not the actual instance. Instead, it is an id used to access the object. When the current scope ends, the id will be made available for garbage collection, but the actual instance will live on in memory. Make sure you call instance_destroy on unneeded instances, or else you will suffer from a memory leak.