# Debugging

### Global Debug Mode

```haxe
// In Main.hx, compile with -debug
lime test windows -debug
```

### System Debug

#### NotesDebug
```haxe
// In PlayState
noteManager.forEachAlive(function(note:Note)
{ 
trace('Note ${note.noteData} at ${note.strumTime}, canHit: ${note.canBeHit}');
});
```

#### Character Debug
```haxe
// In CharacterSprite
debugMode = true; // Disables automatic animations

trace('Current anim: ${animation.curAnim.name}');
trace('Hold timer: ${holdTimer}');
```

#### Driver Debug
```haxe
// In any MusicBeatState
override function stepHit()
{
super.stepHit();
trace('Step ${curStep}, Beat ${curBeat}, Section ${curSection}');

}
```

### FPSCounter

The FPSCounter is always visible on desktop and shows:
- Current FPS vs target
- Memory in MB
- Current state (in debug mode)

```haxe
// Customize in Main.hx
var fpsCounter:FPSCounter = new FPSCounter(10, 3);
fpsCounter.visible = true; // toggle
```

### Common Debug Patterns

```haxe
// visual breakpoint
FlxG.camera.flash(FlxColor.RED, 0.1);

// Log with timestamp
trace('[${Conductor.songPosition}ms] Event triggered');

// Pause execution
if (FlxG.keys.justPressed.F12)
{ 
FlxG.sound.music.pause(); 
vocals.pause();

}
```