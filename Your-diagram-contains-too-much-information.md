Things to watch out for

# Keep unnecessary details out of your diagram

Ask yourself what you're trying to say with your diagram and what you want the reader to remember. You can leave out anything that doesn't help get that message across. So I'm always a fan of keeping diagrams as small as possible.

Your predecessors once said that your teachers actually want you to put loads of detail in your diagrams. They just didn't know why you were supposed to put in so much detail. So [always ask "why"](Always-ask-"why").

Of course, you still need enough detail in your diagrams. See also

* [[The diagrams are not consistent]]
* [[There are too few sequence and state diagrams]]

# Avoid showing the same thing twice

If two classes have a relationship, that already implies a member with a pointer (or something similar) to the other class. You can leave that member out of the diagram. So this example is wrong.

     +--------------------------+
     | Customer                 |
     +--------------------------+     orders +-------+
     | std::list<Order> orders  |----------->| Order |
     +--------------------------+            +-------+
     +--------------------------+

# Be careful with member and parameter types

Especially early on, what matters is that your diagram shows _what_ information a class holds (or a method needs). The exact type can wait until later. That has two benefits.

* You want the reader to focus on what matters. The exact types are often a side issue
* And because they're a side issue, you'll find yourself changing them often. If they aren't in the diagram, you won't have to update it :wink:
