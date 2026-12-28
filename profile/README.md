## Win4wine runs Windows shells on Linux

Cherish memories of 2000s' personal computing without leaving the comfort (and the security) of modern Linux.

This is not produced or endorsed by Microsoft. To stay on the legal side, we never redistribute or modify Windows software. This means:
* You BYOB (bring your own binaries). In case you don't have one, we default to fetch [ReactOS](https://reactos.org/).
* We wrap around `explorer.exe`. This means we heavily modify [Wine](https://www.winehq.org/)[^1].
* We never decompile Windows binaries or use leaked Windows source code.

[^1]: Think of it like "[dead-bugging](https://www.instructables.com/Dead-Bug-Prototyping-and-Freeform-Electronics/)" a chip (`explorer.exe`) taken off a PCB (Windows) with wires (Wine).
