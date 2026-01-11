# Future Changes

This page exists to denote future planned changes.

## Suppress Exceptions
**This section only applies to V2.2.0+**

**There is currently no planned switch date**


In V2.1.0 and below, every check for a game needs to be wrapped in a try catch statement in order to not cause exceptions to be thrown, crashing the program (even for something minor like the game not being found).

V2.2.0 introduced options, and one of these is to suppress these exceptions, instead returning `null` when a non-error (like a missing game) happens.

In order to not break existing apps and backwards compatibility, the default is set to `false`. However, this will be changed in a later version to `true`, therefore to preserve your ability to update without hassle in the future, you should always pass this option.

See [[2 ‐ Constructor Options]]