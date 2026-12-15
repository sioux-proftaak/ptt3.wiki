# Rule of thumb

A handy rule of thumb is to use `static` in a header file only inside a class. Here's an example.

    class GoodName
    {
    public:
      static void methodThatDoesNotNeedAnInstanceVariable();

      static const std::string CONSTANT;
    };

Here's what to avoid.

    static const std::string OTHER_CONSTANT = "something";

"Why?" you might ask. It's because `static` means something completely different inside a `class` declaration than it does outside one.

# `static` inside a `class` declaration

If you use the keyword `static` inside a `class` declaration, that method or variable belongs to the class as a whole. All objects of that type share it.

# `static` outside a `class` declaration

Outside a `class` declaration, `static` means that the variable or function can only be used in the cpp file it's in. In C, this use of `static` prevents name clashes (two functions with the same name in different C files). In C++, we prefer to use namespaces for that.

# So what should you do?

Make sure you know the difference between a _declaration_ and a _definition_. A declaration tells the compiler _that something exists_, and a definition tells the compiler _what it is_. Declarations belong in a header file, and definitions go in a cpp file.

Examples of declarations

    void functionName();

    extern const std::string OTHER_CONSTANT;

Examples of definitions

    void functionName()
    {
      std::cout << "Hello, world\n";
    }

    const std::string OTHER_CONSTANT = "something";
