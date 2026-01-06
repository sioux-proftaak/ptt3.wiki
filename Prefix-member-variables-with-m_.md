Prefixing class member variables with `m_` does a couple of things:

* It makes it easy to distinguish member variables from local ones
* It avoids confusion caused by `this->` being optional in C++
* It avoids problems due to shadowing

Let's take a closer look at all of those items.

# Distinguish member variables from local ones

Especially in longer functions, it is helpful to be able to tell the difference between member variables (that are part of the class) and local ones. That way, when you see for example an assignment, you can tell whether that new value is going to be used somewhere else in this function, or somewhere else in this class.

# Avoid confusion caused by `this->` being optional

One way of distinguishing member variables from local ones, is to use `this->` when accessing member variables. For example, if you see code like `this->buttonPin = 3;`, then you know a member variable is being modified.

However, unlike in for example Java, using `this->` is optional. So you could still write `buttonPin = 3;`. If a local variable `buttonPin` exists, it will get updated, but if not, then the `buttonPin` member is changed (assuming that exists).

Moral of the story: `this->buttonPin` always refers to the member variable, but with just `buttonPin`, you can't tell without reading the rest of the code. Using `m_buttonPin` and `buttonPin` makes it easier to understand what the code is doing, and is harder to get wrong.

# Avoid problems due to shadowing

Shadowing is when two things in different scopes have the same name. In that case you'll be able to use only one of them, and the other is hidden. The simplest example:

```c++
int value = 42;

void f(double value)
{
    std::cout << value << '\n';
}
```
In this example, if you call `f(3.14)`, then `3.14` is printed, and not `42`.

When designing classes, it is very natural, especially in constructors, to give parameters the same name as the members, causing this to happen. For example:

```C++
class Button 
{
public:
    Button(int buttonPin);

private:
    int buttonPin;
}

Button::Button(int buttonPin)
{
    // Here we have two buttonPins. The parameter to the constructor, 
    // and the one in our object
}    
```

There's a few ways out of this. You could use `this->` again:

```C++
Button::Button(int buttonPin)
{
    this->buttonPin = buttonPin;
}    
```

Alternatively, in C++ constructors you can use initializer lists to initialize members:
```C++
Button::Button(int buttonPin)
  : buttonPin(buttonPin)
{}    
```
Initializer lists take some getting used to, but they're warmly recommended. And allthough this does what we intend, it is still weird that the two `buttonPin`s have the same name.

One place where this goes wrong is when we want to hardcode pin values for debugging:
```C++
Button::Button(int buttonPin)
  : buttonPin(buttonPin)
{
    buttonPin = 42; // Assigning to the wrong buttonPin here.
                    // We should have used this->
}    
```

The natural solution is to give the member and the parameter different names, and the `m_` prefix gives us just that:
```C++
Button::Button(int buttonPin)
  : m_buttonPin(buttonPin)
{}    
```
or, if you prefer:
```C++
Button::Button(int buttonPin)
{
    m_buttonPin = buttonPin;
}    
```



