[The point of the design](Design#why-make-a-design) is to find mistakes as early as possible in development. You might also use the design later to divide up the work. That's why it's important for the diagrams in your design to be consistent. An inconsistent system is definitely wrong. And if you and your teammate look at different diagrams when you implement it, your code won't work together.

# Things to watch out for

* If a class appears in several diagrams, it has the same methods and attributes in all of them
  * You can leave out the methods and attributes (please do!) if your diagram [would otherwise get too large](The-diagrams-are-too-large)
* If an object of type A sends a message to an object of type B in a sequence diagram, A and B have a relationship (in the right direction) in the class diagram
* If an object of type A receives a message in a sequence diagram, class A has a method with that name in the class diagram
* For every state diagram, it's clear which class it belongs to
  * For every event in the state diagram, that class has a method (possibly private)
  * For every action (or message sent), there's a method
    * In the class itself (for actions)
    * In the receiving class (for messages to other classes). In this case, the two classes also have a relationship
