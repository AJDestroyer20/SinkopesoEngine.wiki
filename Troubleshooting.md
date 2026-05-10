### "Notes not syncing"

**Cause:** Incorrect offset or incorrectly configured BPM

**Solution:**
```haxe
// Adjust offset in Preferences
preferences.data.noteOffset = -50; // Negative = earlier

// Check BPM
trace('Song BPM: ${SONG.bpm}');
trace('BPM Driver: ${Driver.bpm}');
```

### "AI not working"

**Cause:** AI not initialized or incorrect mode

**Solution:**
```haxe
// Verify
trace('AI Enabled: ${adaptiveAI.enabled}');
trace('AI Mode: ${adaptiveAI.mode}');

// Re-initialize
adaptiveAI.reset();
adaptiveAI.setMode(NORMAL);

```

### "FPS drops with AudioVisualizer"

**Cause:** Too many bars or very frequent updates

**Solution:**
```haxe
// Reduce bars
audioVisualizer.barCount = 32; // Default: 64

// Increase smoothing
audioVisualizer.smoothing = 0.5; // Default: 0.3
```

### "Stickers not appearing"

**Cause:** Sticker assets not found

**Solution:**
```haxe
// Check path
trace(Paths.image('ui/stickers/cool')); // Must exist

//Fallback
if (!sys.FileSystem.exists(stickerPath))
{ 
trace('Sticker not found: $stickerPath'); 
//Use default
}
```

### "Compile errors with Away3D"

**Cause:** Feature flag not defined

**Solution:**
```bash
# Compile with flag
lime test windows -DFEATURE_AWAY3D

# Or in project.xml check
<haxedef name="FEATURE_AWAY3D" if="desktop" />
```

### "Memory leaks"

**Cause:** Objects not destroyed correctly

**Solution:**
```haxe
override function destroy()
{ 
// Clear references 
if (audioVisualizer != null) 
{ 
audioVisualizer.destroy(); 
audioVisualizer = null;

}

if (reactiveAudio != null)

{
reactiveAudio.destroy();
reactiveAudio = null;

}

super.destroy();

}