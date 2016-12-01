Use `build.bat` from *Visual Studio Command Prompt* (or with `vcvarsall.bat` environment). Build creates a `./bin` directory where it outputs the exe file. Build is sensitive to following arguments (in arbitrary order):

- `cl` - Builds with *Microsoft Visual Studio Compiler* (default).
- `gcc` - Builds with *MinGW GCC*.
- `debug` - Builds debug version (default).
- `release` - Builds release version.
- `sdl` - Builds with SDL2 runtime. (experimental)
- `lunity` - Builds Lunity executable. (experimental)
- `luajit` - Builds Lunity with LuaJIT. (experimental)

Every other word specifies the base name of a target (the default target is set to `main`). For example `build example-platformer` builds `example-platformer.c` with `example-platformer.rc` resources, and outputs `bin/example-platformer.exe`.

Some examples:

- `build release example-platformer` - Builds `example-platformer.c` in release mode.
- `build debug example-platformer gcc` - Build `example-platformer.c` in debug mode with GCC.
- `build` - Builds `main.c` in debug mode with MSVC.

### Sublime

I have following `Punity.sublime-project` file that I copy and paste to my Punity projects to easily build within Sublime (with *Ctrl+B*):

```json
{
	"folders":
	[
		{
			"path": "."
		}
	],

	"build_systems":
	[
		{
			"name": "Build",
			"shell_cmd": "\"c:\\Program Files (x86)\\Microsoft Visual Studio 14.0\\VC\\vcvarsall.bat\" & build",
			"file_regex": "^ *([A-z]:.*)[(]([0-9]+)[)]",
			"working_dir": "${project_path}"
		}
	]
} 
```
Please replace `\"c:\\Program Files (x86)\\Microsoft Visual Studio 14.0\\VC\\vcvarsall.bat\"` with a path to your `vcvarsall.bat` if you have a different version of *Visual Studio*.


## Debugging

To debug with *Visual Studio*, run *Visual Studio Command Prompt* (or use `vcvarsall.bat`), `cd` to the `bin` directory and type `devenv main.exe` (where `main.exe` is your executable). Make sure you built your exe with `debug` and `cl` build argument. You can open your source with `Ctrl+O`, setup breakpoints and step through the source code.
