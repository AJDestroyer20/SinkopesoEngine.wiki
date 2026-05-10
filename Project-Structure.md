```
source/
├── Main.hx                 # Entry point + FPSCounter
├── import.hx               # Global imports
│
├── backend/                # Core backend systems
│   ├── Conductor.hx        # Timing & BPM management
│   ├── MusicBeatState.hx   # Base state with beat callbacks
│   ├── Controls.hx         # Input handling
│   └── Preferences.hx      # Settings persistence
│
├── core/
│   ├── enums/             # Type definitions
│   └── structures/        # Data structures (Song, Character, Stage)
│
├── states/                # Game states
│   ├── TitleState.hx
│   ├── MenuState.hx
│   ├── PlayState.hx       # Main gameplay state
│   ├── FreeplayState.hx   # With AudioVisualizer
│   └── OptionsState.hx    # With AI Difficulty option
│
├── substates/
│   ├── PauseSubState.hx
│   ├── GameOverSubState.hx
│   └── StickersSubState.hx # VSlice-style transitions
│
├── gameplay/
│   ├── notes/             # Note system
│   ├── characters/        # Character management
│   ├── events/            # Chart events
│   └── stage/             # Stage builder
│
├── systems/
│   ├── AdaptiveAI.hx      # Smart botplay system
│   ├── audio/
│   │   └── ReactiveAudio.hx
│   ├── rendering/
│   │   ├── ColorSwap.hx
│   │   ├── FrameBufferRenderer.hx
│   │   ├── Pseudo25DRenderer.hx
│   │   └── Away3DIntegration.hx
│   ├── scripting/
│   │   ├── LuaScript.hx
│   │   └── ScriptManager.hx
│   └── video/
│       └── VideoHandler.hx
│
└── utils/
    ├── Paths.hx
    ├── FPSCounter.hx
    ├── AudioVisualizer.hx
    └── Alphabet.hx
```