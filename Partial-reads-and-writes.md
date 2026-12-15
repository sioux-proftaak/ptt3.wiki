In code that handles communication, you often use functions like `read()` and `write()`. You give those functions an array and tell them how long it is. `read()` tries to fill the array with the data it reads, and `write()` tries to write out the data you gave it.

Both `read()` and `write()` return the number of bytes they've processed. It's normal for them to process fewer bytes than you asked for or gave them. So check how many bytes they processed, and if there are any left, call `read()` or `write()` again for the remaining bytes.

Pay attention to the error codes listed in the man page, too. Some are "real" errors (sometimes there's a bug in your program, sometimes the "other end" has unexpectedly stopped or crashed), and for some (such as `EAGAIN` or `EINTR`) you just try the same call again. With non-blocking communication (handy if you only have one thread), `EWOULDBLOCK` means you should try again later.

Remember that bytes sent together don't always arrive together. So come up with a way to tell whether you really have all the bytes. How do you recognize the start of a message? How about the end? That matters even more if the "other end" sends several messages in quick succession. Before you know it, a single `read()` gives you a message and a half.
