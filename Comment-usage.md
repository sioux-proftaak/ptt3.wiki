Comments, especially in older codebases, often tend to be wrong. They weren't always wrong, mind you, but the code changed, and the comments weren't updated. Or the code got copy-paste-modified (a problem in its own), and the comments weren't updated. Hence, I'm not a big fan of comments. As a general rule, you should first try to write your code as clear as possible, and only use a comment as a last resort. In a way, a comment is an admission from the programmer, that he couldn't write any clearer code. Don't feel bad. It happens :wink:

Usually, comments describe one of three things:

* _What_ the code is doing. 

  This usually means you need to add a function to do that particular thing, turning the "what" part into a function name
* _How_ the code is doing it.

  This us usually done by people not yet familiar with the language. Assume that the people reading your code are familiar with the language, or otherwise are using google or some such to learn it. Code (in general) should not be used for teaching programming :wink:

* _Why_ the code is doing it

  This actually warrants a comment. Be sure though, that the why part isn't obvious, or mentioned in your design document.

Special shout-out for very long functions with comments in them breaking the function body into sections. Each of those sections should be turned into functions (they're _what_ style comments). You function body will now become much shorter, with the function names describing the _how_ of what your function is doing.

Second shout-out for starting a file with a comment block
* Don't mention anything obvious (like filename)
* Don't mention anything that can be inferred from version control (date, version, author)
* Copyright might be a valid usage
* Careful with describing the content, as content might change without the comment being updated
  * Where possible, move the comment closer to the content it describes
  * Where possible, refer to the design document (if such a reference isn't obvious)

Third shout-out for api-documentation. I'm a bit torn on this one. There are guidelines that everything on an api should be documented, but I often find that in many cases, I don't have anything non-obvious to mention. 

