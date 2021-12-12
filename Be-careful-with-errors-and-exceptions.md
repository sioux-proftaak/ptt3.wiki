We often find that error codes or enums are used for a variety of things:

* Stuff that can actually happen (io errors)
* Bugs (invalid messages, arguments, ranges, "not supported")
* Resource problems (no memory)

As a general guideline you should use error codes for _recoverable_ errors. Bugs, pre/postcondition failures and such should not be recoverable. The jury is divided on whether resource problems should be recoverable. In the majority of cases it should probably not be. For a thorough explanation, I refer you to [a talk by Herb Sutter][1]. If you're interested in where the C++ language is going, watch the whole thing. Otherwise, start at the indicated point, and stop after the slide on error taxonomy.

As a second general principle, when you define error codes, you should also say something on how the code receiving the error is supposed to recover

[1]: https://youtu.be/ARYP83yNAWk?t=1487

## Herb's taxonomy sheet for easy reference

|   | What to use   | Report-to handler | Handler species |
|---|---------------|-------------------|-----------------|
| Corruption        | Terminate             | User         | Human |
| Bug               | Asserts, contracts    | Programmer   | Human |
| Recoverable error | Exception, error code | Calling code | Code  |
