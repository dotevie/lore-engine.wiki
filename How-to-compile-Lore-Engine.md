# Compilation Guide

## Prerequisites
To compile Lore Engine you'll need the following programs installed **and set up** on your computer:

[Haxe ^4.3.0](https://haxe.org/download/)

[git-scm](https://git-scm.com/downloads)

[Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) (Required to compile for Windows, also install MSVC v142/v143 build tools and a Windows 10/11 SDK)

[Xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12) (Required to compile for Mac/iOS)

Distro equivalent to `base-devel` package (Required to compile for Linux if you don't have C++ build tools installed already)

(If you’re running Linux, you'll need some kind of c++ compiler, such as `g++` or `clang`. You’ll also need your distro-specific version of `libluajit-5.1-2` or the game won’t run.

## Setting Up Libraries
To set up Haxe Libraries, open a terminal or command prompt in the lore-engine directory and run these following commands, in order:

```
haxelib install hmm
haxelib run hmm install
haxelib run lime setup
haxelib run lime setup [windows/mac/linux]
haxelib run lime setup flixel
```

## Compiling
To compile the game, type `lime test [platform]` (e.g. windows, mac, linux) into your terminal or command prompt. 

To more easily debug your mod, add `-debug` to the end of the command.

Lore Engine previously included a separate crash handler, compiled with the `-Dbuildcrash` flag. A crash handler is now included in the main executable, and this is no longer necessary.

The final files go in `export/[debug/release]/[platform]/bin`.

### Happy mod making!