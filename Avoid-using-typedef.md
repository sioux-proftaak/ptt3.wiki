In plain C code (or in old C++ code), you might see `typedef` used as follows:

```C++
typedef struct {
    // Fields here
} StructName;
```
or
```C++
typedef enum {
    // Constantse here
} EnumName;
```

This is redundant usage, and sometimes makes the compiler generate less clear error messages. In C++, instead do:

```C++
struct StructName {
    // Fields here
};
```
and
```C++
enum EnumName {
    // Constants here
};
```
Another use of `typedef` is to introduce an alias for a different typename. As the type gets more complex, this becomes hard to read. Therefore, in modern C++, we prefer to use `using` instead.

