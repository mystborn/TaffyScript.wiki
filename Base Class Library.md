*This is a temporary page highlighting the most important funtions in the Base Class Library (BCL).*

# Data Structures
These functions will function almost exactly the same as they do in Gamemaker. Docs will eventually be added here.

## Grid
* ds_grid_add
* ds_grid_add_disk
* ds_grid_add_grid_region
* ds_grid_add_region
* ds_grid_clear
* ds_grid_copy
* ds_grid_create
* ds_grid_destroy
* ds_grid_get
* ds_grid_get_disk_max
* ds_grid_get_disk_mean
* ds_grid_get_disk_min
* ds_grid_get_disk_sum
* ds_grid_get_max
* ds_grid_mean
* ds_grid_min
* ds_grid_sum
* ds_grid_height
* ds_grid_multiply
* ds_grid_multiply_disk
* ds_grid_multiply_grid_region
* ds_grid_multiply_region
* ds_grid_resize
* ds_grid_set
* ds_grid_set_disk
* ds_grid_set_grid_region
* ds_grid_set_region
* ds_grid_shuffle
* ds_grid_sort
* ds_grid_value_disk_exists
* ds_grid_value_disk_x
* ds_grid_value_disk_y
* ds_grid_value_exists
* ds_grid_value_x
* ds_grid_value_y
* ds_grid_width

## List
* ds_list_add
* ds_list_clear
* ds_list_copy
* ds_list_create
* ds_list_delete
* ds_list_destroy
* ds_list_empty
* ds_list_find_index
* ds_list_find_value
* ds_list_insert
* ds_list_replace
* ds_list_set
* ds_list_shuffle
* ds_list_size
* ds_list_sort

## Map
* ds_map_add
* ds_map_clear
* ds_map_copy
* ds_map_create
* ds_map_delete
* ds_map_destroy
* ds_map_empty
* ds_map_exists
* ds_map_find_value
* ds_map_keys (This one returns all of the keys of the given map as an array).
* ds_map_replace
* ds_map_size

# General Functions

## abs(num)
| Argument | Expected Type |
| --- | --- |
| num | real |

_Description:_ Returns the absolute value of num

*Returns:* real

## array_copy(array)
| Argument | Expected Type |
| --- | --- |
| array | 1D array |

_Description:_ Returns a copy of array.

*Returns:* array

## array_create(length)
| Argument | Expected Type |
| --- | --- |
| length | real |

_Description:_ Creates an array of the given length.

*Returns:* array

## array_equals(array1, array2)
| Argument | Expected Type |
| --- | --- |
| array1 | 1D array |
| array2 | 1D array |

_Description:_ Determines if the elements in array1 are equal to the elements in array2.

*Returns:* bool

## array_height_2d(array)
| Argument | Expected Type |
| --- | --- |
| array | 2D array |

_Description:_ Returns the length of the first rank of the given array.

*Returns:* real

## array_length_1d(array)
| Argument | Expected Type |
| --- | --- |
| array | 1D array |

_Description:_ Returns the length of the array.

*Returns:* real

## array_length_2d(array, int)
| Argument | Expected Type |
| --- | --- |
| array | 2D array |
| n | real  |

_Description:_ Returns the length of a second dimension of an array.

*Returns:* real

## ceil(value)
| Argument | Expected Type |
| --- | --- |
| value | real |

_Description:_ Returns value rounded up to the nearest integer.

*Returns:* real

## choose(..)

_Description:_ Returns one of the given arguments at random.

*Returns:* object

## clamp(value, min, max)
| Argument | Expected Type |
| --- | --- |
| value | real |
| min | real |
| max | real |

_Description:_ Returns a value clamped in between the min and max values.

*Returns:* real

## event_inherited()

_Description:_ Calls an inherited event. Can only be used from within an event.

*Returns:* n/a

## event_perform(event_name)

| Argument | Expected Type |
| --- | --- |
| event_name | string |

_Description:_ Calls the specified event on the instance in the current scope.

*Returns:* n/a

## event_perform_object()

| Argument | Expected Type |
| --- | --- |
| obj | string |
| event_name | string |

_Description:_ Calls the specified event declared by the specified object on the instance in the current scope.

*Returns:* n/a

## floor(value)

| Argument | Expected Type |
| --- | --- |
| value | real |

_Description:_ Returns value rounded down to the nearest integer.

*Returns:* real

## instance_change(new_obj, perform_events)

| Argument | Expected Type |
| --- | --- |
| new_obj | string |
| perform_events | bool |

_Description:_ Changes the type of the current instance, calling its destroy event and its new create event if perform_events == true.

*Returns:* n/a

## instance_copy(perform_events)

| Argument | Expected Type |
| --- | --- |
| perform_events | bool |

_Description:_ Creates a copy of the current instance, calling the copies create event if perform_events == true.

*Returns:* n/a

## instance_create(obj_name)

| Argument | Expected Type |
| --- | --- |
| obj_name | string |

_Description:_ Creates a new instance of the specified object.

*Returns:* real

## instance_destroy(id)

| Argument | Expected Type |
| --- | --- |
| id | real |

_Description:_ Destroys the instance with the specified id.

*Returns:* n/a

## instance_exists(id)

| Argument | Expected Type |
| --- | --- |
| id | real |

_Description:_ Determines if an instance with the specified id exists. 

*Returns:* bool

## instance_find(obj_name, n)

| Argument | Expected Type |
| --- | --- |
| obj_name | string |
| n | real |

_Description:_ Tries to find the nth instance of the specified object. If the instance isn't found, returns noone.

*Returns:* real

## instance_number(obj_name)

| Argument | Expected Type |
| --- | --- |
| obj_name | string |

_Description:_ Determines how many instances of the given object exist.

*Returns:* real

## is_array(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Determines if value is an array.

*Returns:* bool

## is_real(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Determines if value is a real number.

*Returns:* bool

## is_string(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Determines if value is a string.

*Returns:* bool

## is_undefined(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Determines if value is undefined.

*Returns:* bool

## max(..)

_Description:_ Returns the argument with the highest value.

*Returns:* real

## min(..)

_Description:_ Returns the argument with the lowest value.

*Returns:* real

## random(n)

| Argument | Expected Type |
| --- | --- |
| n | real |

_Description:_ Returns a random value between 0 and n (upper bound exclusive).

*Returns:* real

## random_get_seed()

_Description:_ Gets the seed used to start the current random number generator.

*Returns:* real

## random_range(min, max)

| Argument | Expected Type |
| --- | --- |
| min | real |
| max | real |

_Description:_ Returns a number in between min and max (min inclusive, max exclusive).

*Returns:* real

## random_set_seed(seed)

| Argument | Expected Type |
| --- | --- |
| seed | real |

_Description:_ Sets the seed used to start the random number generator.

*Returns:* n/a

## randomise()

_Description:_ Randomly seeds the random number generator.

*Returns:* 

## real(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Converts a string into a real value.

*Returns:* real

## round(value)

| Argument | Expected Type |
| --- | --- |
| value | real |

_Description:_ Rounds value to the nearest integer.

*Returns:* real

## script_execute(name, ..args)

| Argument | Expected Type |
| --- | --- |
| name | string |

_Description:_ Executes the script with the given name with the given arguments.

*Returns:* object

## script_exists(name)

| Argument | Expected Type |
| --- | --- |
| name | string |

_Description:_ Determines if a script with the given name exists.

*Returns:* bool

## show_error(message, throw)

| Argument | Expected Type |
| --- | --- |
| message | string |
| throw | bool |

_Description:_ Outputs an error message, optionally terminating the program.

*Returns:* n/a

## string(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Converts value to a string.

*Returns:* string

## string_byte_at(str, index)

| Argument | Expected Type |
| --- | --- |
| str | string |
| index | real |

_Description:_ Gets the byte at the given index in the string.

*Returns:* real

## string_byte_length(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Gets the length of the byte representation of the string.

*Returns:* real

## string_char_at(str, index)

| Argument | Expected Type |
| --- | --- |
| str | string |
| index | real |

_Description:_ Gets the character in a string at the given index.

*Returns:* string

## string_copy(str, start, count)

| Argument | Expected Type |
| --- | --- |
| str | string |
| start | real |
| count | real |

_Description:_ Copies a portion of a string starting at start with a length of count.

*Returns:* string

## string_count(sub_str, str)

| Argument | Expected Type |
| --- | --- |
| sub_str | string |
| str | string |

_Description:_ Gets the number of occurrences of the sub string in the source.

*Returns:* real

## string_delete(str, index, count)

| Argument | Expected Type |
| --- | --- |
| str | string |
| index | real |
| count | real |

_Description:_ Returns a copy of str deleting count number of characters starting at index.

*Returns:* string

## string_digits(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the string with all non-digit characters removed.

*Returns:* string

## string_insert(sub_str, str, index)

| Argument | Expected Type |
| --- | --- |
| sub_str | string |
| str | string |
| index | real |

_Description:_ Inserts the sub string into the source at the given index and returns the result.

*Returns:* string

## string_length(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the length of the given string.

*Returns:* real

## string_letters(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the string with all non-letter charaters removed.

*Returns:* string

## string_letters_digits(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the string with all non-letter and non-digit characters removed.

*Returns:* string

## string_lower(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the string with all letters converted to lower case.

*Returns:* string

## string_ord_at(str, index)

| Argument | Expected Type |
| --- | --- |
| str | string |
| index | real |

_Description:_ Returns the ordinal value of the character at the specified index.

*Returns:* real

## string_pos(sub_str, str)

| Argument | Expected Type |
| --- | --- |
| sub_str | string |
| str | string |

_Description:_ Returns the index of the sub_str in the source.

*Returns:* real

## string_repeat(str, count)

| Argument | Expected Type |
| --- | --- |
| str | string |
| count | real |

_Description:_ Creates a string with the input repeated a number of times equal to count.

*Returns:* real

## string_replace(str, sub_str, new_str)

| Argument | Expected Type |
| --- | --- |
| str | string |
| sub_str | string |
| new_str | string |

_Description:_ Replaces the first occurrence of sub_str with new_str in the source string.

*Returns:* string

## string_replace_all(str, sub_str, new_str)

| Argument | Expected Type |
| --- | --- |
| str | string |
| sub_str | string |
| new_str | string |

_Description:_ Replaces all occurrences of sub_str with new_str in the source string.

*Returns:* string

## string_set_byte(str, pos, value)

| Argument | Expected Type |
| --- | --- |
| str | string |
| pos | real |
| value | real |

_Description:_ Sets the byte at the given position in the string.

*Returns:* string

## string_upper(str)

| Argument | Expected Type |
| --- | --- |
| str | string |

_Description:_ Returns the string with all letters converted to upper case.

*Returns:* string

## typeof(value)

| Argument | Expected Type |
| --- | --- |
| value | object |

_Description:_ Returns the type of the given value.

*Returns:* string

## variable_global_exists(name)

| Argument | Expected Type |
| --- | --- |
| name | string |

_Description:_ Determines if a global variable with the given name exists.

*Returns:* bool

## variable_global_get(name)

| Argument | Expected Type |
| --- | --- |
| name | string |

_Description:_ Gets the global variable with the given name.

*Returns:* object

## variable_global_get_names()

_Description:_ Gets an array of all of the currently defined global variable names.

*Returns:* 1D array

## variable_global_set(name, value)

| Argument | Expected Type |
| --- | --- |
| name | string |
| value | object |

_Description:_ Sets the global variable with the specified name to the given value.

*Returns:* n/a

## variable_instance_exists(inst, name)

| Argument | Expected Type |
| --- | --- |
| inst | real |
| name | string |

_Description:_ Determines if a variable with the given name exists on the given instance.

*Returns:* bool

## variable_instance_get(inst, name)

| Argument | Expected Type |
| --- | --- |
| inst | real |
| name | string |

_Description:_ Gets the variable with the given name from the specified instance.

*Returns:* object

## variable_instance_get_names(inst)

| Argument | Expected Type |
| --- | --- |
| inst | real |

_Description:_ Gets an array of the names of all of the variables defined by the specified instance.

*Returns:* 1D array

## variable_instance_set(inst, name, value)

| Argument | Expected Type |
| --- | --- |
| inst | real |
| name | string |
| value | object |

_Description:_ Sets the variable with the given name on the specified instance to the given value.

*Returns:* n/a