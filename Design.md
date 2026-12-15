# A design vs. a design document

We distinguish between
* Making a design (often on scraps of paper or a whiteboard)
* Making a design document (with a word processor and diagrams drawn with a tool)

Always start with a design for any code you write. Once you've got the hang of it, you might be able to make a design in your head, but unless the problem is really small, you'll often draw at least one diagram on scrap paper. Whether you then take the time and effort to make a design document depends on the situation. Maybe a customer or project lead asks for one. Maybe some teammates weren't involved in making the design and can't make sense of the rough sketches. Or maybe you have a long-running project and need the document to bring new teammates up to speed.

# Why make a design?

You've probably heard that the later in development you find a mistake, the more expensive it is to fix. In the industry project, mistakes you find during the final delivery are the most expensive of all. You've run out of chances to fix them, and your grade may depend on them.

Mistakes you find during (manual) testing are a little cheaper. Mistakes you find in automated tests or code reviews are cheaper still. And of course the cheapest time to find mistakes is in the design phase, before you've written the code.

To find mistakes in your design, it needs to have enough detail. Then you can ask yourself how, for example, a class will work. What messages does it receive? What does it do then? What information does it need? Where does that information come from?

To answer questions like these, start by working out the scenarios (use cases) that matter for your system. Then "act out" what will actually happen (maybe in your head). If it gets really complicated, draw sequence diagrams or other pictures to get a clear idea of how your system will work. You may find it a bit tricky at first, but you'll get better with practice. And as you go, your design "grows" as you add more and more detail.

So make sure your design has enough detail, that all the diagrams are consistent, and that there's enough information about the _behavior_ of the system. That means sequence and state diagrams.

The goal is to find out whether you've chosen the right interfaces and state transitions. You can leave most of the sequence diagrams you draw during a session like this out of your design document (unless the scenario is particularly interesting). What I'm after is that the next time I come by and ask "what would happen if...", you can say "ah, we thought of that. It'll work just fine because...". You want your team to feel confident that you haven't overlooked anything big.

# More benefits of making a design

A design helps you find mistakes early in development. But there are other benefits. Once you've made the design with your team, you should all have a clear picture of what you're going to build. And it should be the same picture for everyone. (Check this from time to time by asking each other what you're actually going to do.)

A design also helps you divide up the work. We often see one person doing "the server" and someone else doing "the client". But you could also agree that one person builds class A and another builds class B. One of those classes could handle communication. Since one person then implements both sides of the communication, you might run into fewer communication problems.

# The design document

The point of a design document goes beyond "documenting the design". Teams that think that's the whole point often make one big diagram with all the information and plonk it into a Word document. Then they throw it "over the wall" and leave the reader to figure out what matters. And because the reader doesn't know the design (yet), that's hard work. It's a bit like giving someone who wants to learn Dutch a dictionary. Everything's in there, but the reader has very little to go on when deciding what's important.

Instead, imagine you have to explain to a new teammate how your system works. You wouldn't start by showing them your most detailed class diagram. You might start with a picture showing the components in the system. Then you'd tell them about the messages those components exchange. Later, you can explain the inner workings of your client or server, or the low-level details of communication.

Try to structure your design document along those lines. At each point in the story, use diagrams that support what you're trying to say. Include everything that matters to that part of the story, and feel free to leave the rest out. A design document (and especially any single diagram in it) doesn't have to be exhaustive. It's always a simplified view of reality that highlights what matters and leaves out what doesn't.

I always compare a design document to an episode of CSI. It should make clear
* **What** your system will do (use cases, often already in the requirements document)
* **Who** will do it (which systems, components and classes are involved)
* **How** they'll do it (state and sequence diagrams)
* **Why** they'll do it that way (what other ways could you have solved this problem, and why did you choose this particular solution?)
