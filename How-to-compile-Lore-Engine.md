# Compilation Guide

## Prerequisites
To compile Lore Engine you'll need the following programs installed **and set up** on your computer:

[Haxe](https://haxe.org/download/) (Please stop using Haxe 4.1.5.)

[git-scm](https://git-scm.com/downloads)

[VS Community](https://visualstudio.microsoft.com/vs/community/) (Only required on windows and needed for compiling to Windows on Windows, specifically `MSVC v142 - VS 2019 C++ x64/x86 build tools` and `Windows SDK (10.0.17763.0)`.)

[Xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12) (Only required on Mac and needed for compiling to Mac on Mac. Please note compiling is not tested on Mac, and I'm not responsible if it doesn't work.)

(If you’re running Linux, you'll need some kind of c++ compiler, such as `g++` or `clang`. You’ll also need your distro-specific version of `libluajit-5.1-2` or the game likely won’t even run. I’m not sure about this, but it bugged out for me. If you want to try without installing it, be my guest. Please report if it works.)

## Setting Up Libraries
To set up Haxe Libraries, open a terminal or command prompt and run these following commands, in order:

```
haxelib install lime
haxelib install openfl
haxelib install flixel
haxelib run lime setup
lime setup flixel
haxelib git hscript-lore https://github.com/sayofthelor/hscript-lore
haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc
haxelib git linc_luajit https://github.com/nebulazorua/linc_luajit
haxelib git flixel-shadertoy-shader-lr https://github.com/sayofthelor/flixel-shadertoy-shader-lr
haxelib install hxCodec
haxelib install haxeui-core
haxelib install haxeui-openfl
```

## Compiling
To compile the game, type `lime test [windows][mac][linux]` into your terminal or command prompt. To debug your mod, add `-debug` to the end of the command.

The final files go in `export/[debug/release]/[platform]/bin`.

### Happy mod making!