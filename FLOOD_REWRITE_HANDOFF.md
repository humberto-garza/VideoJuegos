# Flood: A Homage & Archive

## The Story of How It Was Made

---

### The Beginning (January - May 2016)

Nine years ago, three students from Tecnológico de Monterrey came together to create something special for their final video game development assignment. They called themselves **"Left & Right"** with the slogan *"Whatever you like"*.

**The Team:**
- **José Humberto Garza Rosado** (A00808689) - The Creative Engine
  - Strengths: Motivation, Responsibility, Creativity, Optimism
  - Role: Lead Artist (70% art production), Lead Programmer (50%), Animation (50%)

- **Sergio Díaz** (A01192313) - The Project Leader
  - Strengths: Teamwork, Disposition, Planning
  - Role: Project Manager (80% leadership), Programmer (50%), Artist (30%)

- **Ana Karen Beltrán** (A01192508) - The Administrative Lead
  - Strengths: Dedication, Teamwork, Java Knowledge, Disposition
  - Role: Documentation, Quality Assurance, Milestone Tracking

### Their Commitments

The team made promises to each other that guided their work:

> - Constant communication (WhatsApp, Facebook, in-person)
> - Follow company guidelines
> - Comment code correctly
> - Consult before changing any code
> - Use GitHub
> - Document changes
> - Give users what they want
> - Work as a team
> - Fulfill assigned responsibilities

### The Vision

They wanted to create an **educational puzzle game** that would help students aged 9-12 learn Chemistry, Mathematics, and Geography while having fun. But they didn't just want to make any game - they designed it with real users in mind.

### The User Research

The team went to **"Ciudad de los Niños"** (City of Children) school to interview real students. From this research, they created three personas:

**Manuel Flores (11 years old)** - The Colorblind Gamer
> Manuel is a 6th grader who is colorblind. His favorite hobby is playing eye-catching video games. He also loves basketball. The challenge: Make the game enjoyable without color being a limitation.

**Marielle Urquiza (12 years old)** - The Expert Gamer
> Marielle is a restless 7th grader who loves music and fighting games. She's been gaming since 3rd grade and has played everything. The challenge: Make the game challenging enough to keep her engaged.

**Javier Gutierrez (9 years old)** - The Busy Student
> Javier is a 4th grader involved in many school activities. He dedicates so much time to studying that he rarely plays video games. The challenge: Make the game attractive and quick to learn.

### The Design Philosophy

The team established clear usability metrics:

| Goal | Target | Best Case |
|------|--------|-----------|
| Clicks to start playing | 3 clicks | 1 click |
| Tutorial views needed | 1 time | 0 times |
| Help button clicks | 1 time | 0 times |
| Level completion | At least 1 | Complete game |

### The Name: "Flood"

The game was called **Flood** - a metaphor for knowledge flooding in, and for the rising tide mechanic where colored squares would "flood" the grid if not cleared in time.

### The Result

After months of work - late night meetings (10:30 PM to 1:30 AM!), countless hours of coding, and careful design - they created a fully functional educational game with:

- 6 unique game modes
- 3 subject categories (Chemistry, Math, Geography)
- Custom fonts and graphics
- Original soundtrack and sound effects
- Accessibility considerations for colorblind players
- 4,615 lines of Java code
- 93 image assets
- Professional documentation

**The game was completed and submitted as their final project in May 2016.**

---

## Extracted Requirements

### Game Overview

| Attribute | Value |
|-----------|-------|
| **Type** | Educational Quiz/Puzzle Game |
| **Target Age** | 9-12 years old |
| **Platform** | Desktop (originally Java, now Web) |
| **Resolution** | 900 x 768 pixels |
| **Frame Rate** | 40 FPS |
| **Languages** | Spanish (primary), supports accents |

### Core Gameplay Loop

```
1. Player sees a question on the left panel
2. Player types the answer letter-by-letter using keyboard
3. On CORRECT answer:
   → Square eliminated with splash animation
   → Points added to score
   → Next question appears
4. On WRONG answer:
   → Points deducted
   → Sound effect plays
   → Answer display clears for retry
```

### Six Game Modes

#### Mode 1: Random Squares (Default)
- Colored squares appear randomly on the 5x5 grid
- Player eliminates squares by answering correctly
- **Win:** Score > 100 points
- **Lose:** Grid fills completely
- **Difficulty:** Spawn rate 50-20ms intervals

#### Mode 2: Fill & Clear
- Entire 5x5 grid starts pre-filled
- Answer 20 questions correctly to win
- **Win:** 20 correct answers
- **Lose:** Grid empties before goal

#### Mode 3: Rising Tide
- Squares appear from bottom and rise up like water
- Gravity/column-based physics
- **Win:** Score > 100 points
- **Lose:** Grid fills from top
- **Difficulty:** Spawn rate 45-10ms intervals

#### Mode 4: Layer Unlocking (Capas)
- Grid has 3 color layers (blocked → dark → active)
- Adjacent squares unlock when you answer correctly
- **Win:** Unlock center square (index 12)
- Pattern: Checkerboard + center

#### Mode 5: Cross Pattern (Tache)
- Only cross-shaped squares (9 total in T-shape) are playable
- **Win:** Clear all 9 cross squares
- Strategic positioning challenge

#### Mode 6: Full Grid Blocking
- Entire grid filled; squares randomly become blocked
- Race against time as blocking increases
- **Win:** Clear all 25 squares

### Question Categories

| Category | Content | File |
|----------|---------|------|
| Chemistry | Periodic table elements (30+ items) | Quimica.txt |
| Mathematics | Basic operations (30+ items) | Matematicas.txt |
| Geography | Mexican states & capitals (32 items) | Geografia.txt |
| Custom | User-defined questions | User upload |

**Question Format:** `Question,Answer,PointValue`

Examples:
- Chemistry: `Hidrógeno,H,1`
- Math: `1x2,2,1`
- Geography: `Jalisco,Guadalajara,14`

### Scoring System

```
Base Points = (PointValue % 10) + 1

CORRECT ANSWER: +Base Points
WRONG ANSWER:   -(Base Points/3 + 1)
HINT USAGE:     -(Base Points/3) per hint
```

### Controls

**Keyboard:**
- Arrow Keys (↑↓←→) - Navigate grid selector
- ENTER - Confirm/change current square
- Letter/Number Keys - Type answer
- Space/Period/Dash - Special characters

**Mouse:**
- Hint Button - Reveals next letter (costs points)
- Menu Buttons - Category selection, start game
- Control Buttons - Pause, sound toggle, back to menu

### UI Components

1. **Left Panel (660x768)**
   - Question display
   - Answer input display
   - 5x5 game grid (110x110px squares, 4px margins)
   - Selector highlight

2. **Right Panel (240x768)**
   - Score display
   - Level indicators (1-6)
   - Play/Pause button
   - Help button (6-frame tutorial)
   - Sound toggle
   - Back to Menu button

3. **Banners/Overlays**
   - Level Up notification
   - Level Down (loss) notification
   - Game Won celebration
   - Pause screen
   - Exit confirmation dialog

### Visual Assets Required

| Category | Count | Description |
|----------|-------|-------------|
| Game backgrounds | 2 | Main game, menu |
| Square graphics | ~7 | Color variations per palette |
| Menu buttons | 12+ | Play, help, categories, etc. |
| Side panel UI | 15+ | Score, levels, controls |
| Animations | 19 | Splash/elimination frames |
| Tutorial frames | 6 | Instruction sequence |
| Fonts | 4 | Custom.ttf, CustomL.ttf, Score.ttf, Numbers.ttf |

### Audio Assets Required

| Sound | Purpose | Original File |
|-------|---------|---------------|
| Background Music | Looping gameplay track | Loop.wav (8.3 MB) |
| Move/Click | UI navigation | click_tiny.wav |
| Eliminate | Correct answer | eliminateline.wav |
| Wrong | Incorrect answer | wrong.wav |
| Level Up | Progression | LevelUp.wav |
| Lose | Game over | lose1.wav |

### Accessibility Features

- Multiple color palettes (7 colors each)
- Palette randomization per level
- No time pressure per question (unlimited thinking time)
- Visual + audio feedback
- Hint system available
- Pause functionality

---

## Modern Rewrite Plan

### Recommended Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | React + TypeScript | Type safety, component-based, large ecosystem |
| **Game Engine** | Phaser.js or vanilla Canvas/WebGL | Lightweight, perfect for 2D puzzle games |
| **Styling** | Tailwind CSS + CSS Modules | Rapid development, responsive design |
| **State Management** | Zustand or Jotai | Simple, performant, TypeScript-friendly |
| **Audio** | Howler.js | Cross-browser audio, sprites, looping |
| **Build Tool** | Vite | Fast builds, HMR, great DX |
| **Deployment** | Vercel or Netlify | Free tier, CDN, easy deployment |
| **PWA Support** | Vite PWA Plugin | Offline play, installable |

### Project Structure

```
flood-rewrite/
├── public/
│   ├── assets/
│   │   ├── images/           # All game graphics
│   │   ├── sounds/           # Audio files (compressed)
│   │   └── fonts/            # Custom fonts (WOFF2)
│   └── questions/            # Question JSON files
├── src/
│   ├── components/
│   │   ├── Game/
│   │   │   ├── Grid.tsx
│   │   │   ├── Square.tsx
│   │   │   ├── Selector.tsx
│   │   │   └── Animation.tsx
│   │   ├── UI/
│   │   │   ├── QuestionDisplay.tsx
│   │   │   ├── AnswerInput.tsx
│   │   │   ├── SidePanel.tsx
│   │   │   └── Banners.tsx
│   │   └── Menu/
│   │       ├── MainMenu.tsx
│   │       ├── CategorySelect.tsx
│   │       └── Instructions.tsx
│   ├── game/
│   │   ├── GameEngine.ts     # Core game loop
│   │   ├── GameModes.ts      # 6 game mode implementations
│   │   ├── Board.ts          # Grid logic (translated from Tablero.java)
│   │   ├── Scoring.ts        # Point calculations
│   │   └── QuestionLoader.ts # Question file parsing
│   ├── hooks/
│   │   ├── useGameState.ts
│   │   ├── useKeyboard.ts
│   │   └── useAudio.ts
│   ├── stores/
│   │   └── gameStore.ts      # Zustand store
│   ├── types/
│   │   └── index.ts          # TypeScript interfaces
│   ├── utils/
│   │   ├── textNormalizer.ts # Spanish accent handling
│   │   └── colorPalettes.ts
│   ├── App.tsx
│   └── main.tsx
├── docs/
│   └── ORIGINAL_STORY.md     # This document (archive)
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

### Implementation Phases

#### Phase 1: Foundation
- [ ] Set up Vite + React + TypeScript project
- [ ] Configure Tailwind CSS
- [ ] Set up basic routing (Menu ↔ Game)
- [ ] Create game store with Zustand
- [ ] Implement keyboard input handling

#### Phase 2: Core Game Engine
- [ ] Implement 5x5 grid rendering (Canvas or DOM)
- [ ] Create Square component with color states
- [ ] Implement Selector movement with arrow keys
- [ ] Port text normalization for Spanish accents
- [ ] Build question loader (JSON format)

#### Phase 3: Game Modes
- [ ] Implement Mode 1: Random Squares
- [ ] Implement Mode 2: Fill & Clear
- [ ] Implement Mode 3: Rising Tide (with gravity)
- [ ] Implement Mode 4: Layer Unlocking
- [ ] Implement Mode 5: Cross Pattern
- [ ] Implement Mode 6: Full Grid Blocking

#### Phase 4: UI/UX
- [ ] Design responsive layout (mobile support)
- [ ] Create question/answer display components
- [ ] Build side panel with all controls
- [ ] Implement banner system (level up, pause, etc.)
- [ ] Add hint button functionality

#### Phase 5: Polish
- [ ] Integrate Howler.js for audio
- [ ] Add splash animation for correct answers
- [ ] Implement color palette system
- [ ] Add particle effects (optional)
- [ ] Create smooth transitions

#### Phase 6: Deployment
- [ ] Optimize assets (compress images/audio)
- [ ] Configure PWA for offline play
- [ ] Set up Vercel/Netlify deployment
- [ ] Add analytics (optional)
- [ ] Create shareable game links

### Key Technical Considerations

1. **Spanish Character Support**
   ```typescript
   // Port from original Java Normalizer logic
   const normalizeText = (text: string): string => {
     return text
       .normalize('NFD')
       .replace(/[\u0300-\u036f]/g, '')
       .toLowerCase();
   };
   ```

2. **Game Loop**
   ```typescript
   // Use requestAnimationFrame for smooth 40 FPS
   const FRAME_TIME = 25; // ms (40 FPS)

   useEffect(() => {
     let lastTime = 0;
     const gameLoop = (currentTime: number) => {
       if (currentTime - lastTime >= FRAME_TIME) {
         update();
         lastTime = currentTime;
       }
       requestAnimationFrame(gameLoop);
     };
     requestAnimationFrame(gameLoop);
   }, []);
   ```

3. **Responsive Grid**
   ```css
   .game-grid {
     display: grid;
     grid-template-columns: repeat(5, 1fr);
     gap: 4px;
     aspect-ratio: 1;
     max-width: min(100vw - 240px, 550px);
   }
   ```

### New Features to Consider

| Feature | Priority | Description |
|---------|----------|-------------|
| Mobile Support | High | Touch controls, responsive layout |
| Leaderboards | Medium | Local storage or simple backend |
| Custom Questions | Medium | JSON file upload or editor |
| Multiplayer | Low | Real-time competition mode |
| More Categories | Medium | Add English, History, Science |
| Achievements | Low | Badges for milestones |
| Dark Mode | Medium | System preference detection |
| Localization | Low | English translation |

---

## Asset Migration Guide

### Images to Convert

All original images are in PNG format. For web optimization:

```bash
# Convert to WebP for smaller sizes
for img in *.png; do
  cwebp -q 80 "$img" -o "${img%.png}.webp"
done
```

### Audio to Convert

Original WAV files are large (8.3 MB for background music). Convert to:
- **MP3** for wide compatibility
- **OGG** for modern browsers

```bash
# Convert to MP3 (128kbps is fine for game audio)
ffmpeg -i Loop.wav -codec:a libmp3lame -b:a 128k loop.mp3

# Also create OGG version
ffmpeg -i Loop.wav -codec:a libvorbis -q:a 4 loop.ogg
```

### Fonts

Convert TTF to WOFF2 for web:

```bash
# Using fonttools
pip install fonttools brotli
for font in *.ttf; do
  pyftsubset "$font" --output-file="${font%.ttf}.woff2" --flavor=woff2
done
```

---

## Original Files Reference

### Source Code Files (17 Java classes)

| File | Lines | Purpose |
|------|-------|---------|
| Flood.java | 740 | Main game controller, JFrame |
| Tablero.java | 980 | Game board (5x5 grid) logic |
| Cuadro.java | 207 | Individual square |
| SidePanel.java | ~300 | Right panel UI |
| BannerMenu.java | ~100 | Main menu system |
| DisplayPregunta.java | ~80 | Question display |
| DisplayRespuesta.java | ~80 | Answer input display |
| Pregunta.java | 63 | Question data structure |
| Animacion.java | ~60 | Splash animation |
| Base.java | ~80 | Sprite base class |
| SoundClip.java | ~60 | Sound effect player |
| MakeSound.java | ~80 | Background music loop |
| Coordenada.java | 52 | 2D coordinate container |
| Menu.java | ~150 | Legacy menu |

### Documentation Files

| Path | Content |
|------|---------|
| Entregas/1Entrega/README.md | Team formation, roles, FODA analysis |
| Entregas/2Análisis/README.md | User research, personas, usability metrics |
| Entregas/1Entrega/Documents/Compromisos.md | Team commitments |
| Entregas/1Entrega/Documents/Roles.md | Role definitions |

---

## Conclusion

**Flood** represents not just a game, but a story of collaboration, learning, and passion. Three students came together in 2016 to create something meaningful - an educational tool that was designed with real users in mind, built with professional practices, and completed with pride.

This rewrite is an opportunity to:
1. **Preserve** the original vision and game design
2. **Modernize** the technology for web accessibility
3. **Honor** the work of the original team
4. **Share** the game with a new generation of players

The core mechanics are solid. The user research was thorough. The game design is thoughtful. All that remains is to bring Flood into the modern web era.

---

*"Whatever you like"*
— Left & Right, 2016

---

## Quick Start for Developers

```bash
# Clone and setup
git clone <repo-url>
cd flood-rewrite
npm create vite@latest . -- --template react-ts

# Install dependencies
npm install zustand howler

# Copy original assets
cp -r ../Proyecto_Final/Flood/src/Flood/Images ./public/assets/images
cp -r ../Proyecto_Final/Flood/src/Flood/Sounds ./public/assets/sounds
cp -r ../Proyecto_Final/Flood/src/Flood/Files ./public/questions

# Start development
npm run dev
```

---

**Document Version:** 1.0
**Created:** December 2024
**Original Game:** January-May 2016
**Time Since Original:** ~9 years
