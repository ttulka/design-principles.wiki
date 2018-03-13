Node.js imagines JavaScript as a systems language. As a systems language, JavaScript can manipulate memory buffers, processes and streams, and files and sockets.

- Command-line tools (in shell script style) - `$ node` or `$node script.js`
- Process control functions to oversee child processes.
- Buffer object to deal with binary data.
- TCP or UDP sockets with comprehensive event-driven callbacks.
- DNS lookup.
- HTTP and HTTPS client/server.
- Filesystem access.
- Built-in rudimentary unit testing support through assertions.

- No DOM, nor any other browser capability.

## Architecture
- **Asynchronous event-driven** model - **non-blocking**.
- **A single execution thread** (less overhead than thread-based architectures - no waiting on I/O or context switching).
- **Callbacks**-based simpler concurrency model.

Global object `process` holds information about the environment:
- process.argv[N]
- process.env.ENV_VAR

## References
- David Herron: Node.JS Web Development
- Sandro Pasquali: Mastering Node.js