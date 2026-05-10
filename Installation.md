### Requirements
```bash
#Haxe 4.3.0+
haxelib install lime
haxelib install openfl
haxelib install flixel
haxelib install flixel-addons
haxelib install grig.audio
```

### Optional Dependencies (Desktop)
```bash
haxelib install hxvlc
haxelib install linc_luajit
haxelib install discord_rpc
haxelib git away3d https://github.com/openfl/away3d
```
or just run the **setup.bat/sh** file

### Compilation
```bash
#Windows
lime test windows

#Linux
lime test linux

#HTML5
lime test html5 -debug
```