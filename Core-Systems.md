# Core Systems (basic)

### 1. Conductor (Timing System)

```haxe
// The Conductor handles all game timing
Conductor.changeBPM(120);

Conductor.mapBPMChanges(SONG);

/ Automatic getters
var currentBeat:Int = Conductor.curBeat;

var currentStep:Int = Conductor.curStep;

var songPos:Float = Conductor.songPosition;

```

**Debug Tips:**
- If the notes are not synchronized, check `Conductor.offset`
- For debugging, add: `trace('Step: ${Conductor.curStep}, Pos: ${Conductor.songPosition}');`

### 2. AdaptiveAI System

```haxe
// In PlayState
adaptiveAI = new systems.AdaptiveAI();

adaptiveAI.enabled = true;
adaptiveAI.setMode(NORMAL); // AUTO, EASY, NORMAL, HARD, EXTREME

// Toggle with key 7
if (FlxG.keys.justPressed.SEVEN)
{ 
adaptiveAI.enabled = !adaptiveAI.enabled;
}
```

**AI modes:**
- **AUTO**: Perfect, 0% misses, hitWindow: 5ms
- **EASY**: 85% accuracy, 15% miss chance
- **NORMAL**: 95% accuracy, 5% miss chance
- **HARD**: 98% accuracy, 2% miss chance
- **EXTREME**: 99.5% accuracy, hitWindow: 10ms

**Debug:**
```haxe
trace('AI Mode: ${adaptiveAI.mode}');
trace('Player Accuracy: ${playerAccuracy}%');
trace('AI Adapting: ${adaptiveAI.missChance}');
```

### 3. ReactiveAudio + AudioVisualizer

```haxe
// In FreeplayState
var visualizer:AudioVisualizer = new AudioVisualizer(x, y, instSound);
add(display);

// Access audio data
var bassLevel:Float = reactiveAudio.bassIntensity;
var midLevel:Float = reactiveAudio.midIntensity;
var trebleLevel:Float = reactiveAudio.trebleIntensity;

// Check bass kick
if (reactiveAudio.getBassKick(0.8))
{ 
// Make visual bump
}
```

**Debug:**
```haxe
trace('Bass: ${reactiveAudio.bassIntensity}');
trace('Mid: ${reactiveAudio.midIntensity}');
trace('Treble: ${reactiveAudio.trebleIntensity}');
```

### 4. Pseudo 2.5D Renderer

```haxe
var renderer:Pseudo25DRenderer = new Pseudo25DRenderer(640, 360);

// Project 3D point to 2D
var point:Point = renderer.project3DTo2D(x, y, z);

// Apply perspective to sprite
renderer.applyPerspective(sprite, x3D, y3D, z3D);

// Move camera
renderer.setCamera(0, 0, -500);
renderer.rotateCamera(deltaX, deltaY, deltaZ);
```

**Debug:**
```haxe
trace('Camera: ${renderer.cameraX}, ${renderer.cameraY}, ${renderer.cameraZ}');
trace('Scale for Z=${z}: ${renderer.getScaleForZ(z)}');
```

### 5. Away3D Integration

```haxe
#if FEATURE_AWAY3D
var away3d:Away3DIntegration = new Away3DIntegration(800, 600);

// Add 3D objects
var cube:Mesh = away3d.addCube(100, 0xFF0000);
var sphere:Mesh = away3d.addSphere(50, 0x00FF00);

// In update()
away3d.update();

// Move camera
away3d.setCamera(0, 100, -500);
away3d.lookAt(0, 0, 0);

#end
```

**Debug:**
```haxe
trace('Models count: ${away3d.models.length}');
trace('Camera: ${away3d.view3D.camera.position}');
```

### 6. StickersSubState (VSlice Transitions)

```haxe
// Transition to another state
openSubState(new StickersSubState(PlayState));

// Or from any state
FlxG.switchState(new StickersSubState(MenuState));

```

**Customization:**
```haxe
// In StickersSubState
var stickerTypes:Array<String> = ['cool', 'good', 'sick', 'combo'];
stickerCount = 12; // More stickers = more animation
```