As your project grows, you'll want to be able to see which applications and libraries depend on which others. You'll also want to [encapsulate](Encapsulation) your libraries properly. One way to do that is to avoid using `..` in an `#include`. If you need a header file outside the current directory and its subdirectories, add an `-I` argument to your Makefile that points to the directory you need.

That has a few advantages
* All dependencies on other projects are in the Makefile. You don't have to look through individual cpp or header files
* It also means less work if you move your project somewhere else. You only have to update the Makefiles
* You can quickly check in your Makefile that you only add `inc` directories to the include path. And that's good for [[Encapsulation]]
