# Why this assignment?

The skeleton demo is relatively new. We used to see you struggle to fit "communication" into your design during the design phase. And at the final delivery, components often wouldn't work together because of "communication problems".

In industry, too, when a technology is new, you often run a few experiments (prototypes) before you get it properly up and running. Those experiments also give you the experience you need to decide how to fit that new technology into your design.

The point of this assignment is to get that experience. You'll learn how to write communication code that actually works and get a rough idea of how the communication components fit into your design.

# What needs to be done before you can start?

Before you start, it's important to know
* Roughly which (and how many) parts your system will consist of
  * Think servers (laptops), Raspberry Pi, EV3, Arduino...
* How they'll probably communicate
  * Think TCP/IP, serial...

If all goes well, you'll have a rough answer to both questions after your sales pitch.
* It's especially important to know whether you'll use Arduinos. You'll need to communicate over a serial connection, and you probably can't just use your Linux code on the Arduino.
* Whether you use laptops, Raspberry Pis or EV3s matters less. All three run Linux, so you can probably use the same code for all of them.

# What are you supposed to do?

## Write functions or classes to set up communication and send and receive strings

The idea is to use these functions later in your actual product. So make sure they work well and are well tested.

* See if you can send an empty string. What do you receive at the other end?
* See if you can send a really large string (say, 100 kilobytes). Does it arrive intact? Why or why not?
* Your code needs to run on every system you use, and you need functions for every protocol you use (serial, TCP/IP, ...).

You'll probably run some experiments and write a few prototypes to get this far. The end result should be something you can use in your actual product.

## Write a simple application for each component in your system that sends simple messages

If you chose the maze solver, for example, you could write
* A scanner that receives a "scan" message and sends back a (hardcoded) maze
* A printer that receives a "print" message with a maze and displays it on screen
* A server that sends a "scan" message to the scanner and forwards the result to the printer

Don't think too hard about the exact protocol yet. You can work that out later when you start on the design. For now, a few simple strings are enough.

# What do you do with this next?

At the very least, you now have working communication functions, so you shouldn't have communication problems at the final delivery.

Since you already have a fully working system, you can start doing "continuous integration" when you get to implementation. Extend the components you have now with "real" functionality, and do it in such a way that communication between the components keeps working.

One way to divide up the work
* Someone implements the server requirements
* Someone implements the client requirements
* Someone takes care of communication between the client and the server

A few things to watch out for
* Make sure you implement the requirements in the right order. If the server needs to send a message, the person handling communication needs to make that possible, and the person working on the client needs to make sure it handles the message properly. And maybe the client will want to send a message back.
* The person handling communication will be changing code in the client one moment and in the server the next. So make sure your design keeps communication separate from the rest of the code.
