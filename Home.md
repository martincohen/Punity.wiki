The most important things to keep in mind:

- Punity does not have any error handling. Anytime it detects an invalid state, it'll terminate (with `ASSERT`). It is essential to use debugger. (see [[Building|Building]])
- Punity can [only be built with Visual Studio 2015](https://github.com/martincohen/Punity/issues/5) and higher (or MinGW). (see [[Building|Building]])
- Punity doesn't use dynamic memory allocation. (see [[Memory|Memory]])
- Punity is strictly 8-bit, so it uses an indexed palette of 256 RGB colors (with 0 being reserved for transparency). (see [[Assets|Assets]])
- Punity only uses software rendering (with a bit of help from SIMD uncle), *SDL2* and *OpenGL* are only used to blit the final frame to the screen (and for vsync, ehm.)

# Documentation

- [[Building|Building]]
- [[Memory|Memory]]
- [[Assets|Assets]]
- [[Drawing|Drawing]]
- [[Entities|Entities]]
- [[Input|Input]]
- [[Window|Window]]

# Addons

- [[Tiled Format|TiledSupport]]