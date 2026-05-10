### Conductor API

```haxe
class Conductor
{ 
// Properties (read-only) 
static var songPosition:Float; // Current song position in ms 
static var curBeat:Int; // Current beat 
static var curStep:Int; // Current step 
static var curSection:Int; // Current section 
static var crochet:Float; // Beat duration in ms 
static var stepCrochet:Float; // Step duration in ms 

//Methods 
static function changeBPM(newBpm:Float):Void; 
static function mapBPMChanges(song:Song):Void; 
static function reset():Void; 
static function recalculateTimings():Void;
}
```

### AdaptiveAI API

```haxe
class AdaptiveAI
{ 
var mode:AIMode; // AUTO/EASY/NORMAL/HARD/EXTREME 
var enabled:Bool; 

function setMode(newMode:AIMode):Void; 
function shouldHitNote(note:Note, songPosition:Float):Bool; 
function adaptToPlayer(accuracy:Float, misses:Int, total:Int):Void; 
function reset():Void;
}
```

### ReactiveAudio API

```haxe
class ReactiveAudio
{ 
var bassIntensity:Float; // 0.0 - 1.0 
var midIntensity:Float; 
var trebleIntensity:Float; 

function update():Void; 
function getBassKick(threshold:Float):Bool; 
function destroy():Void;
}
```