## Description
GenericStruct is a base class designed for structured data that allows dynamic field creation based on type hints. It provides methods for packing and unpacking binary data, ensuring that all fields adhere to the specified types.

## Attributes
* _type_hints (dict): A dictionary that maps field names to their respective types, based on the class's type hints.

## Methods
* __init__(**kwargs): Initializes a new instance of GenericStruct with given field values. Raises a ValueError if an unknown field is provided.

* __setattr__(name: str, value: Any): Validates and sets attribute values, ensuring they conform to the defined types.

* pack() -> bytes: Packs the structure's fields into a binary representation.

* unpack(data: bytes): Unpacks binary data into a new instance of the class, reading field values according to their types.

* to_dict() -> dict: Converts the structure to a dictionary representation.

* __eq__(other) -> bool: Compares two GenericStruct instances for equality based on their attributes.

* __repr__() -> str: Returns a string representation of the instance, displaying all class attributes and their values.

## Example Usage
```python
Copy code
class MyStruct(GenericStruct):
    a: INT32
    b: FLOAT
    c: CHAR

# Create an instance
my_instance = MyStruct(a=42, b=3.14, c='A')

# Pack the instance into binary format
binary_data = my_instance.pack()

# Unpack the binary data back into an instance
new_instance = MyStruct.unpack(binary_data)

# Display the dictionary representation
print(new_instance.to_dict())
```