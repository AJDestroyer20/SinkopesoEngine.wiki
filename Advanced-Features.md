### Custom Note Types

```haxe
// In Note.hx
class CustomNote extends Note
{ 
public function new(strumTime:Float, noteData:Int) 
{ 
super(strumTime, noteData); 

//Custom behavior 
loadGraphic(Paths.image('customNote')); 
} 

override function update(elapsed:Float) 
{ 
super.update(elapsed); 

//Custom logic 
}
}
```

### LuaScripting

```haxe
//Load script
var script:LuaScript = new LuaScript('mods/custom/script.lua');

// Call function
script.call('onCreate', []);
script.call('onUpdate', [elapsed]);

//Set variable
script.set('health', health);
script.set('curBeat', curBeat);

// Get variable
var customValue:Float = script.get('customValue');
```

### Custom Shaders

```haxe
// Create custom shader
class MyShader extends FlxShader
{ 
@:glFragmentSource(' 
#pragma header 

uniform float time; 

void main() 
{ 
vec4 color = flixel_texture2D(bitmap, openfl_TextureCoordv); 
color.rgb += sin(time) * 0.1; 
gl_FragColor = color; 
} 
') 

public function new() 
{ 
super(); 
}
}

// Use in sprite
var myShader:MyShader = new MyShader();
sprite.shader = myShader;
```