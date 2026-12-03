# Socket Programming Prototype

An incomplete C++17 socket-programming workspace. The CMake target builds `main.cpp`, which currently resolves a passive IPv4 address for port 8080, releases the `addrinfo` result, and exits. It does not yet create a listening socket or implement a chat server.

The repository also contains separate socket example source files; the root CMake target does not build them.

## Build

Requires CMake 3.27 or newer and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build
./build/chat_refactor
```

The current executable is a setup exercise, not a usable network service. No automated test suite is included.
