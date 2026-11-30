# raylib-media-player
My fake-fork of [raylib-media](https://github.com/cloudofoz/raylib-media). fake fork because I want a vastly different project structure and don't need everything the original repo has.

The goal of this project is to add a number of keyboard shortcuts for common actions I'd like. I will also integrate ImGui and replace the original UI with ImGui based UI.

Once that's done, I'll fork my own repo to create a tool which allows me to review multiple video files at once, creating annotations for them which will be highly searchable both through their text files, and through a custom interface.

# Basic Setup
Download this repository to get started.

Place your version of the raylib source in `build/external/raylib`. This repo has only been tested with the 6.0 release.

Ensure you have ffmpeg available at `C:\ffmpeg`. I originally got the files from [here](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases#release-autobuild-2026-11-21-12-37). [Alt link](https://github.com/FFmpeg-Builds/FFmpeg-Builds)

# Adding External Libraries 

Quickstart is intentionally minimal — it only includes what is required to compile and run a basic raylib project.  
If you want to use extra libraries, you can add them to the `build/premake5.lua` file yourself using the links function.

You can find the documentation for the links function here https://premake.github.io/docs/links/

### Example: adding the required libraries for tinyfiledialogs on Windows
tinyfiledialogs requires extra Windows system libraries.
The premake file uses filters to define options that are platform specific
https://premake.github.io/docs/Filters/

Using the windows filter adds these libraries only to the windows build.
```
filter "system:windows"
    links {
        "Comdlg32",
        "User32",
        "Ole32",
        "Shell32"
    }
```

### Cross-platform reminder
If you add a library, make sure to add its required dependencies for all platforms you plan to support (Windows, Linux, MacOS).
Different libraries will have different dependencies on different platforms.


# License / Attributions
Originally generated using Raylib-Quickstart by Jeffery Myers, marked with CC0 1.0. To view a copy of this license, visit https://creativecommons.org/publicdomain/zero/1.0/

Based on [cloudofoz/raylib-media](https://github.com/cloudofoz/raylib-media)

Development FFmpeg binaries provided by [FFmpeg-Builds/FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds)
