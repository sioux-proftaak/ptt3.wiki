Sometimes, you might be tempted to include paths to tools on your laptop in your code. Typically in `Makefile`s or `.vscode` or something. Don't. Because unless your colleagues have the tools in the exact same location, things won't work for them.

There's two ways out of this:
* Agree with your team to have stuff installed in a standard location
  * Then use those locations
  * and document your decision
* Add a document on how to setup vscode or whatever to build your archive