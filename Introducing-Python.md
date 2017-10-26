## Chapter 2: Py Ingredients: Numbers, Strings, and Variables
### Python built-in types:
* booleans
* integers
* floats
* strings

Python is *strong typed*.

### Type Conversions:
To change other Python data types to an integer, use the `int()` function.

## Chapter 3: Py Filling: Lists, Tuples, Dictionaries, and Sets
* **tuples**: can contain different type, **immutable**
* **lists**: can contain different type, **mutable**

### Tuples versus Lists
* Tuples use less space.
* You can’t clobber tuple items by mistake.
* You can use tuples as dictionary keys (see the next section).
* Named tuples can be a simple alternative to objects.
* Function arguments are passed as tuples

## Chapter 7: Mangle Data Like a Pro
### Binary Data
* `bytes` is immutable, like a tuple of bytes
* `bytearray` is mutable, like a list of bytes

#### Create bytes and bytearray from list:
```
blist = [1, 2, 3, 255]
the_bytes = bytes(blist)
the_byte_array = bytearray(blist)
```

#### Create bytes literally
```
data = b'\x89PNG\r\n\x1a\n\x00\x00'
```

#### Convert Binary Data with struct
With `struct` library, you can convert binary data to and from Python data structures.
```
width, height = struct.unpack('>LL', data[16:24])
```
'`>`' means big endian

'`L`' specifies a 4-byte unsigned long integer

So, it will convert 8 bytes to 2 unsigned long integer
