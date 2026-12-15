# Encapsulation

You've learned that when you make a class, you can make things `public` or `private`. The idea is to make all the methods the user needs public and keep all the implementation details private. That has several benefits.

* Maintainability. You can change private things to your heart's content, because you know nobody else uses them anyway. When you change public things, you need to review more code, run more tests and generally be more careful.
* Robustness. If users of your class can't change certain (member) variables or call certain (member) functions, you know your object is always in a consistent state. You don't need to do as much defensive programming. That means less code in the end, and the less code you write, the fewer mistakes you make.

So encapsulation is good for your code. And you can use it in more places than just the `public` and `private` sections of your classes.

## Encapsulation in cpp files

In languages like Java and C#, we don't distinguish between `source` and `header` files. In C and C++, we do, and you can use that for encapsulation. Put public classes, functions and constants in a header file. Other cpp files can include the header and use what's in it. Put private classes, functions and constants in a cpp file. Since they aren't in the header, other cpp files can't include them or use them.

## Encapsulation in libraries

You can also encapsulate at the [library level](Build-libraries). Libraries typically have an `inc` or `include` directory with all the (public) header files other people can use. There's often also a `source` or `src` directory with cpp files and headers for use within the library. A header in a `src` directory is like "package scope" in Java or the `internal` keyword in C#.
