# Crimeopolly - Project Plan & Technical Blueprint

> A Criminally Good Way to Play the One Board Game That Turns Friends Into Enemies and Enemies Into Profit

---

## Tech Stack

### Engine: Unity 6 LTS (Free Personal Tier)
- **Cost**: Free up to $200K annual revenue. No royalties below that.
- **Language**: C# scripting
- **Why**: Industry-standard. Massive Asset Store (100K+ assets). Enormous community. Excellent cross-platform support. Best tutorials/documentation ecosystem.
- **Multiplayer**: Unity Netcode for GameObjects + Lobby/Relay services (free tier available)
- **Platforms**: Windows, macOS, Linux, Android, iOS, WebGL from one codebase
- **Visual**: 2.5D isometric with Universal Render Pipeline (URP)

### Architecture
- **Pattern**: Finite State Machine (FSM) for turn management
- **Networking**: Client-server via Unity Netcode (server-authoritative)
- **Data**: ScriptableObjects for game content + JSON for configuration
- **Visual**: 2.5D isometric board with URP lighting and depth
- **Hidden Info**: Server filters state per-player (inventories, stashes never sent to opponents)
- **Item System**: Buckshot Roulette-style active use - items used strategically before/during your turn action, creating tactical tension

---

## Prerequisites - What You Need Installed

### Required
1. **Unity Hub** - Download from https://unity.com/download
   - Install Unity 6 LTS through the Hub
   - Select modules: WebGL Build Support, Android Build Support, iOS Build Support
   - ~5-10 GB disk space

2. **Visual Studio 2022** or **VS Code + C# extension**
   - Unity Hub can install Visual Studio for you during setup
   - VS Code is lighter; install the "C# Dev Kit" extension

3. **Git + Git LFS** - For versioning large binary assets (textures, models, audio)
   ```
   git lfs install
   git lfs track "*.png" "*.psd" "*.tga" "*.jpg"
   git lfs track "*.fbx" "*.obj" "*.blend"
   git lfs track "*.wav" "*.mp3" "*.ogg"
   git lfs track "*.unity" "*.prefab"
   ```

### Optional (for later phases)
- **Blender 3.6+** - Free 3D modeling for tokens, dice, buildings
- **Aseprite** - Pixel art / sprite work ($20, or use free LibreSprite)
- **GIMP / Krita** - Free texture painting
- **Audacity** - Free sound editing

---

## Unity Project Structure

```
Crimeopoly/
├── Assets/
│   ├── _Project/                        # All our game code & assets
│   │   ├── Art/
│   │   │   ├── Board/                   # Board textures & materials
│   │   │   ├── Cards/                   # Card face/back sprites
│   │   │   ├── Tokens/                  # Player token models/sprites
│   │   │   ├── Properties/              # Property card art
│   │   │   ├── Items/                   # Item icons by rarity
│   │   │   ├── Buildings/               # Safehouse & Cartel HQ models
│   │   │   ├── Dice/                    # Dice models (d6, d12, d20, d100)
│   │   │   ├── UI/                      # Buttons, panels, icons
│   │   │   └── Fonts/                   # Crime/noir themed fonts
│   │   │
│   │   ├── Audio/
│   │   │   ├── SFX/                     # Dice rolls, cash, cards, raids
│   │   │   └── Music/                   # Menu theme, game loop, tension
│   │   │
│   │   ├── Data/                        # ScriptableObjects & JSON configs
│   │   │   ├── ScriptableObjects/
│   │   │   │   ├── Properties/          # PropertyDataSO assets
│   │   │   │   ├── Cards/               # CardDataSO assets
│   │   │   │   ├── Items/               # ItemDataSO assets
│   │   │   │   └── CrewRoles/           # CrewRoleDataSO assets
│   │   │   └── JSON/
│   │   │       ├── board_layout.json
│   │   │       ├── rules_config.json
│   │   │       └── rarity_tables.json
│   │   │
│   │   ├── Prefabs/
│   │   │   ├── Board/
│   │   │   │   ├── BoardSpace.prefab
│   │   │   │   ├── PropertySpace.prefab
│   │   │   │   ├── RaidSpace.prefab
│   │   │   │   └── CornerSpace.prefab
│   │   │   ├── Tokens/
│   │   │   │   └── PlayerToken.prefab
│   │   │   ├── Buildings/
│   │   │   │   ├── Safehouse.prefab
│   │   │   │   └── CartelHQ.prefab
│   │   │   ├── UI/
│   │   │   │   ├── PropertyCard.prefab
│   │   │   │   ├── CardReveal.prefab
│   │   │   │   ├── ItemSlot.prefab
│   │   │   │   └── DiceRoller.prefab
│   │   │   └── Effects/
│   │   │       ├── CashBurst.prefab
│   │   │       └── RaidAlert.prefab
│   │   │
│   │   ├── Scenes/
│   │   │   ├── MainMenu.unity
│   │   │   ├── GameBoard.unity
│   │   │   ├── Lobby.unity
│   │   │   └── Tests/
│   │   │       ├── TestDice.unity
│   │   │       ├── TestBoard.unity
│   │   │       └── TestCards.unity
│   │   │
│   │   ├── Scripts/
│   │   │   ├── Core/                    # Singleton managers
│   │   │   │   ├── GameManager.cs       # Master game controller
│   │   │   │   ├── TurnManager.cs       # FSM turn state machine
│   │   │   │   ├── DataManager.cs       # Loads ScriptableObjects & JSON
│   │   │   │   ├── AudioManager.cs      # Sound playback
│   │   │   │   └── NetworkManager.cs    # Multiplayer networking
│   │   │   │
│   │   │   ├── Board/                   # Board logic
│   │   │   │   ├── Board.cs             # Board controller
│   │   │   │   ├── BoardSpace.cs        # Base space logic
│   │   │   │   ├── PropertySpace.cs     # Buyable property space
│   │   │   │   ├── RaidSpace.cs         # Raid encounter
│   │   │   │   └── CornerSpace.cs       # GO, Lockup, etc.
│   │   │   │
│   │   │   ├── Player/                  # Player systems
│   │   │   │   ├── Player.cs            # Player data & state
│   │   │   │   ├── PlayerController.cs  # Human input
│   │   │   │   ├── AIController.cs      # AI decision making
│   │   │   │   └── Inventory.cs         # Item inventory
│   │   │   │
│   │   │   ├── Systems/                 # Game subsystems
│   │   │   │   ├── DiceSystem.cs        # d6/d12/d20/d100 rolling
│   │   │   │   ├── PropertySystem.cs    # Buy/sell/mortgage/upgrade
│   │   │   │   ├── CardSystem.cs        # Deck management & draws
│   │   │   │   ├── ItemSystem.cs        # Items, rarity, active use
│   │   │   │   ├── StashSystem.cs       # Hidden economy
│   │   │   │   ├── SandwichSystem.cs    # Territorial control
│   │   │   │   ├── CrewSystem.cs        # Crew role management
│   │   │   │   └── SavingThrow.cs       # Saving throw resolution
│   │   │   │
│   │   │   ├── UI/                      # UI controllers
│   │   │   │   ├── HUD.cs
│   │   │   │   ├── PropertyCardUI.cs
│   │   │   │   ├── InventoryPanelUI.cs
│   │   │   │   ├── DiceRollerUI.cs
│   │   │   │   ├── TradeDialogUI.cs
│   │   │   │   └── CardRevealUI.cs
│   │   │   │
│   │   │   ├── Data/                    # ScriptableObject definitions
│   │   │   │   ├── PropertyDataSO.cs
│   │   │   │   ├── CardDataSO.cs
│   │   │   │   ├── ItemDataSO.cs
│   │   │   │   ├── CrewRoleDataSO.cs
│   │   │   │   └── RulesConfigSO.cs
│   │   │   │
│   │   │   └── Enums/                   # Shared enumerations
│   │   │       ├── GameEnums.cs
│   │   │       └── ItemEnums.cs
│   │   │
│   │   └── Animations/
│   │       ├── TokenMove.anim
│   │       ├── DiceRoll.anim
│   │       ├── CardFlip.anim
│   │       └── CashBurst.anim
│   │
│   ├── Plugins/                         # Third-party plugins
│   ├── TextMeshPro/                     # Text rendering (auto-imported)
│   └── Settings/                        # URP pipeline settings
│
├── Packages/
│   └── manifest.json                    # Unity package dependencies
├── ProjectSettings/
│   └── ProjectSettings.asset
├── .gitignore
├── .gitattributes                       # Git LFS tracking
├── LICENSE
├── README.md
└── docs/
    └── PROJECT_PLAN.md
```

---

## Development Phases

### Phase 0 - Project Setup (Week 1)
**Goal**: Unity project created, version control configured, opens and runs.

**Tasks**:
- [ ] Install Unity Hub + Unity 6 LTS (with WebGL, Android, iOS modules)
- [ ] Create new Unity project: 3D (URP) template
- [ ] Create `_Project/` folder structure (all directories above)
- [ ] Set up Git LFS (`.gitattributes` for binary assets)
- [ ] Configure project: 1920x1080 reference resolution, URP settings
- [ ] Set up TextMeshPro (import TMP essentials)
- [ ] Create empty singleton managers (GameManager, TurnManager, DataManager)
- [ ] Verify project builds and runs (empty scene)

**Key Files**: `.gitignore`, `.gitattributes`, singleton stubs
**Test**: Project opens in Unity, Play mode runs without errors

---

### Phase 1 - Core Data Models (Week 2-3)
**Goal**: All game data defined. DataManager loads and serves it.

**Tasks**:
- [ ] Create ScriptableObject classes: `PropertyDataSO`, `CardDataSO`, `ItemDataSO`, `CrewRoleDataSO`, `RulesConfigSO`
- [ ] Create `GameEnums.cs` (SpaceType, CardDeck, ItemRarity, CrewRole, TurnState, etc.)
- [ ] Define `board_layout.json` - all 40 spaces
- [ ] Define `rules_config.json` - all tunable game constants
- [ ] Create ScriptableObject assets for all 22+ properties
- [ ] Create ScriptableObject assets for both card decks (30-40 cards total)
- [ ] Create ScriptableObject assets for all items with rarity tiers
- [ ] Create ScriptableObject assets for crew roles
- [ ] Build `DataManager.cs` to load and serve all data
- [ ] Create `rarity_tables.json` for item drop probability

**Dependencies**: Phase 0
**Test**: Enter Play mode, DataManager prints all loaded data to console

---

### Phase 2 - Game State Machine (Week 3-5)
**Goal**: Full turn loop in console/debug. No visuals but complete game logic.

**Tasks**:
- [ ] Build `TurnManager.cs` with FSM:
  ```
  GAME_SETUP → TURN_START → WAITING_FOR_ROLL → ROLLING →
  MOVING → RESOLVING_SPACE → PLAYER_ACTIONS → END_TURN → ... → GAME_OVER
  ```
- [ ] Build `Player.cs` - cash, position, owned properties, inventory, stash, crew role
- [ ] Build `DiceSystem.cs` - d6 pair (movement), d12, d20, d100
- [ ] Build `GameManager.cs` - setup, player creation, win conditions
- [ ] Space resolution: unowned (buy), owned (pay rent), raid, card draw, corners
- [ ] Build `PlayerController.cs` - human input via UI buttons
- [ ] Build `AIController.cs` - basic AI (buy if affordable, random choices)
- [ ] Doubles logic: extra turn on doubles, 3 doubles → Lockup
- [ ] Lockup: bail, roll doubles to escape, or wait 3 turns

**Dependencies**: Phase 1
**Test**: Full game loop in console - turns, buying, rent, cards, bankruptcy

---

### Phase 3 - Board & UI (Week 5-8)
**Goal**: Visual 2.5D isometric board, playable with mouse/touch.

**Tasks**:
- [ ] Build isometric board layout (placeholder art OK)
- [ ] `Board.cs` + `GameBoard.unity` - render all 40 spaces in isometric grid
- [ ] `BoardSpace` prefabs - clickable, hover highlights, ownership colors
- [ ] `PlayerToken` prefab - moves along board path with smooth tween
- [ ] `DiceRoller` prefab - 3D dice with physics roll or animated sequence
- [ ] `HUD` - player bar: name, cash, property count, turn indicator
- [ ] `PropertyCardUI` - popup on space click showing full details
- [ ] Camera setup - fixed isometric angle, optional zoom
- [ ] Main menu scene: New Game / Local / Online / Settings / Quit
- [ ] Player setup screen: choose token, name, crew role, player count

**Dependencies**: Phase 2
**Test**: Play full local game visually. Tokens move, dice roll, properties show ownership.

---

### Phase 4 - Property System (Week 8-10)
**Goal**: Full property management with Crimeopolly mechanics.

**Tasks**:
- [ ] Buy property with confirmation dialog
- [ ] Mortgage/unmortgage with interest
- [ ] Turf completion detection (own all in a color group)
- [ ] Street Tax (rent multiplier for complete Turfs)
- [ ] Safehouse building (1-4 per property, must build evenly)
- [ ] Cartel HQ (replaces 4 Safehouses, max upgrade)
- [ ] Infrastructure properties with scaling rent
- [ ] Trading UI between players
- [ ] Bankruptcy: forced sell/mortgage, asset liquidation, elimination
- [ ] Auction system when player declines to buy

**Dependencies**: Phase 3
**Test**: Complete a Turf, build Safehouses → Cartel HQ, verify rent scales. Trade.

---

### Phase 5 - Card System (Week 10-12)
**Goal**: Both decks functional with all effects.

**Tasks**:
- [ ] `CardSystem.cs` - shuffle, draw, discard, reshuffle
- [ ] "Street Cred" deck (replaces Chance) - all card effects
- [ ] "Underground" deck (replaces Community Chest) - all card effects
- [ ] Saving throw mechanic: roll d20 vs difficulty to resist negative effects
- [ ] Raid encounters on raid spaces: d12 roll + card draw
- [ ] Card reveal animation (flip from deck)
- [ ] "Get Out of Lockup Free" holdable card
- [ ] Cards that interact with stash, items, other players

**Dependencies**: Phase 4
**Test**: Draw every card, verify effects. Test saving throws at various DCs.

---

### Phase 6 - Advanced Mechanics (Week 12-16)
**Goal**: All unique Crimeopolly systems working.

**Tasks**:
- [ ] **Item System (Buckshot Roulette-style active use)**:
  - Items acquired from raids, card draws, certain spaces
  - 6 inventory slots max, must choose what to keep
  - Use items BEFORE your dice roll or DURING space resolution (max 2/turn)
  - Items create tactical decisions: use now for advantage or save for defense?
  - Rarity tiers: Common (60%), Uncommon (25%), Rare (12%), Ultra Rare (3%)
  - Full inventory panel UI with item details, use button, discard

- [ ] **Sandwich / Protection Racket**:
  - Detect when your properties surround an opponent's
  - Opponent pays protection money (15% of rent) to you on top of normal rent
  - Strategic property acquisition matters

- [ ] **Stash System**:
  - Hidden cash reserve (opponents can't see amount)
  - Deposit/withdraw at any time during your turn
  - Protected from some card effects but vulnerable to raids (25% exposure)
  - Risk/reward: stashed cash is safer but can't be used to buy/build

- [ ] **Crew Roles**:
  - Chosen at game start, each has passive + active ability
  - Affects playstyle (aggressive, defensive, economic, deceptive)

**Dependencies**: Phase 5
**Test**: Each system via dedicated test scenes. Full game with everything enabled.

---

### Phase 7 - Multiplayer (Week 16-20)
**Goal**: Online multiplayer with hidden information.

**Tasks**:
- [ ] `NetworkManager.cs` using Unity Netcode for GameObjects
- [ ] Unity Lobby + Relay integration (free tier: handles NAT traversal)
- [ ] Lobby scene: create/join game, player list, ready up, share code
- [ ] Server-authoritative state: server validates all moves
- [ ] Per-player state filtering: opponents never see inventory/stash contents
- [ ] NetworkVariable sync for public state (board, positions, cash)
- [ ] ServerRpc for all actions (roll, buy, trade, use item)
- [ ] Reconnection handling
- [ ] In-game text chat

**Dependencies**: Phase 6
**Test**: Two+ players over internet, full game. Hidden info stays hidden.

---

### Phase 8 - Polish & Ship (Week 20-24+)
**Goal**: Release quality.

**Tasks**:
- [ ] Sound effects for all actions
- [ ] Background music (menu, gameplay, tension moments)
- [ ] Particle effects (cash, upgrades, raids)
- [ ] Interactive tutorial (guided first game)
- [ ] AI difficulty levels (Easy/Medium/Hard)
- [ ] Settings: audio, resolution, controls
- [ ] Save/Load game state (local games)
- [ ] Final art pass (replace all placeholders)
- [ ] Export: Windows, WebGL, Android, iOS
- [ ] Platform testing & optimization
- [ ] Store page setup (Steam $100, Google Play $25, itch.io free)

**Dependencies**: Phase 7
**Test**: Full playtesting on all platforms. Performance profiling on mobile.

---

## Key Architecture Patterns

### Turn State Machine
```
GAME_SETUP → TURN_START → ITEM_USE_WINDOW → WAITING_FOR_ROLL → ROLLING_DICE →
MOVING_TOKEN → RESOLVING_SPACE → POST_RESOLUTION_ITEMS → PLAYER_ACTIONS → END_TURN →
(next player) ... → GAME_OVER
```

Note the two item windows per turn (Buckshot Roulette style):
1. **Pre-roll**: Use items before rolling (scout ahead, manipulate dice, protect yourself)
2. **Post-resolution**: Use items after landing (counter rent, boost raid results, escape effects)

### Server-Authority Model
```
Client:   Sends ACTION (e.g., "use_item", item_id)
Server:   Validates against full game state (does player have item? is it their turn? valid timing?)
Server:   Processes action, updates authoritative state
Server:   Sends FILTERED state to each client
          (Player A: full inventory visible | Player B: sees "3 items" only)
```

### Unity-Specific Patterns
- **ScriptableObjects** for static game data (properties, cards, items) - editable in Inspector
- **Singleton MonoBehaviours** for managers (DontDestroyOnLoad)
- **Events/Actions** for decoupled communication (C# events, UnityEvents)
- **DOTween** (free Asset Store) for smooth animations
- **TextMeshPro** for all text rendering

---

## Recommended Free/Cheap Unity Assets

| Asset | Purpose | Cost |
|-------|---------|------|
| DOTween | Animation/tweening | Free |
| TextMeshPro | Text rendering | Built-in |
| Cinemachine | Camera control | Built-in |
| Unity Netcode | Multiplayer | Free |
| Unity Lobby + Relay | Online matchmaking | Free tier |
| NaughtyAttributes | Inspector QoL | Free |
| Kenney Game Assets | Placeholder art | Free |
| Mixkit / Freesound | Sound effects | Free |

---

## Platform Export Targets

| Platform | Method | Store | Cost |
|----------|--------|-------|------|
| Windows | Unity build | Steam | $100/title |
| macOS | Unity build | Steam | included |
| Linux | Unity build | Steam / itch.io | included |
| WebGL | Unity WebGL build | itch.io / own site | Free |
| Android | Unity Android build | Google Play | $25 one-time |
| iOS | Unity iOS build | App Store | $99/year |

**Recommended launch**: WebGL (free, instant) → Steam (PC) → Android → iOS

---

## Free Tools & Resources

- **Unity 6 LTS**: Game engine (free under $200K revenue)
- **Visual Studio 2022 Community**: C# IDE (free)
- **Blender**: 3D modeling (free, MIT)
- **Krita**: 2D painting (free)
- **GIMP**: Image editing (free)
- **Audacity**: Sound editing (free)
- **LMMS / MuseScore**: Music creation (free)
- **Kenney.nl**: Free game assets
- **OpenGameArt.org**: Free CC-licensed art
- **Freesound.org**: Free CC-licensed sounds
