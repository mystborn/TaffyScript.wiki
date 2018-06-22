# ds_map
A ds_map is a simple dictionary (also known as map, hashmap, associative array, etc) object.

# Fields

## count

_Description:_ Gets the number of items added to the map.

*Returns:* number

## keys

_Description:_ Gets an array of the keys added to the map.

*Returns:* array

# Constructor

## new()

_Description:_ Initializes an empty map.

*Returns:* ds_map

# Scripts

## add(key, value)
| Argument | Expected Type | Description |
| --- | --- | --- |
| key | object | The key of the element to add. |
| value | object | The value of the element to add. |

_Description:_ Attempts to add the key and value to the map. If the key has already been added, returns false.

*Returns:* bool

## clear()

_Description:_ Clears all elements from the map.

*Returns:* null

## contains_key(key)
| Argument | Expected Type | Description |
| --- | --- | --- |
| key | object | The key to search for. |

_Description:_ Determines if the key has previously been added to the map.

*Returns:* bool

## copy()

_Description:_ Creates a shallow copy of the map.

*Returns:* ds_map

## get(key)
| Argument | Expected Type | Description |
| --- | --- | --- |
| key | object | The key of the element to get. |

_Description:_ Attempts to get the value with the specified key. Returns null if the key wasn't found.

*Returns:* object

## remove(key)
| Argument | Expected Type | Description |
| --- | --- | --- |
| key | object | The key of the element to remove. |

_Description:_ Attempts to remove the element with the specified key. If the key couldn't be found, returns false.

*Returns:* bool

## set(key, value)
| Argument | Expected Type | Description |
| --- | --- | --- |
| key | object | The key of the element to set. |
| value | object | The value of the element to set. |

_Description:_ Sets the element with the specifed key within the map. Can overwrite previously added keys.

*Returns:* null