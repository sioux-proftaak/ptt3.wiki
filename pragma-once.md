When you use `#include` to include a header file, you really only want to read it if it hasn't already been included. There are two ways to do that. One uses `#ifdef`.

    #ifndef MACHINES_H
    #define MACHINES_H

    // The rest of the header file goes here

    #endif

The other uses `#pragma once`.

    #pragma once

    // The rest of the header file goes here

Old compilers didn't support `#pragma once`, but luckily all the compilers you're likely to run into today do. Just as well, because `#pragma once` has quite a few advantages over the `#ifdef` approach.

* You don't have to come up with a unique include guard (here, `MACHINES_H`)
* You can't forget the `#endif`
* The compiler can process the file faster, because it can stop reading at `#pragma once` if it needs to, without looking for the `#endif` that might be somewhere after it
