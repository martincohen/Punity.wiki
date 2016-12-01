The most important things to keep in mind:

- Punity does not have any error handling. Anytime it detects an invalid state, it'll terminate (with `ASSERT`). It is essential to use debugger. (see [[Building|Building]])
- Punity can [only be built with Visual Studio 2015](https://github.com/martincohen/Punity/issues/5) and higher (or MinGW). (see [[Building|Building]])
- Punity doesn't use dynamic memory allocation. (see [[Memory|Memory]])
- Punity is strictly 8-bit, so it uses an indexed palette of 256 RGB colors (with 0 being reserved for transparency). (see [[Assets|Assets]])

# Documentation

- [[Building|Building]]
- [[Memory|Memory]]
- [[Assets|Assets]]
- [[Drawing|Drawing]]
- [[Input|Input]]
- [[Window|Window]]