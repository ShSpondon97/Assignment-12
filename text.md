What is the V8 Engine?
-> Google's C++ engine that compiles and runs JavaScript into fast machine code.

Why is V8 important for Node.js?
-> It's the core that lets Node execute JavaScript outside the browser.

Main responsibility of V8?
-> To compile, execute JavaScript, and manage memory (including garbage collection).

Synchronous vs Asynchronous?
-> Synchronous runs tasks one-by-one waiting for each to finish, while asynchronous starts a task and moves on without waiting.

What is the Call Stack?
-> A last-in-first-out structure that tracks which function is currently running and what comes next.

What is the Event Loop?
-> A mechanism that pushes waiting tasks onto the call stack whenever it's empty.

Why is the Event Loop needed?
-> To keep single-threaded Node responsive by handling slow tasks without freezing the program.

How does the Event Loop help async code?
-> It queues finished background tasks' callbacks and runs them once the call stack is free.

What is libuv?
-> A C library that gives Node its event loop and handles non-blocking I/O across operating systems.

What tasks does libuv handle?
-> File operations, network requests, DNS lookups, timers, and thread-pool work.
