# Orbital Drift - Game Specification

## Project Overview
- **Project Name**: Orbital Drift
- **Type**: 3D Physics-based space navigation game
- **Core Functionality**: Navigate a spacecraft using gravitational slingshots between planetary bodies, collecting energy orbs to complete levels
- **Target Users**: Casual gamers who enjoy physics puzzles and skill-based gameplay

## Visual & Rendering Specification

### Scene Setup
- **Camera**: Third-person follow camera with smooth lerp tracking
- **Lighting**: 
  - Ambient light (0x1a1a2e, intensity 0.3)
  - Point light on player ship (cyan glow)
  - Directional light (soft white) for planetary definition
- **Environment**: Deep space with procedural starfield (1000+ particles), subtle nebula fog

### Materials & Effects
- **Player Ship**: Emissive cyan wireframe with trail particles
- **Planets**: Wireframe spheres with gradient fills, each planet has unique color (coral, mint, violet, gold)
- **Energy Orbs**: Pulsing emissive spheres with glow (yellow/white)
- **Orbital Trails**: Fading line segments showing ship trajectory
- **Post-processing**: Bloom effect for emissive elements

### Color Palette
- Background: Deep navy (#0a0a1a)
- Player: Cyan (#00ffff)
- Planets: Coral (#ff6b6b), Mint (#4ecdc4), Violet (#a855f7), Gold (#fbbf24)
- Orbs: Bright yellow (#fef08a)
- UI: White with cyan accents

### 3D Assets
- Player: Custom geometry (elongated octahedron)
- Planets: IcosahedronGeometry with detail level 2
- Orbs: SphereGeometry with emissive material
- Stars: Points geometry with random positions

## Simulation Specification

### Physics
- **Type**: Custom gravity simulation (not full rigid body)
- **Gravity Model**: Each planet exerts gravitational force: F = G * m1 * m2 / r²
- **Player Movement**: Thrust-based with momentum conservation
- **Gravity Constant**: Tunable for gameplay (default: 500)
- **Timestep**: Variable with deltaTime clamping (max 0.05s)

### Parameters
- Ship thrust force: 15 units
- Ship max velocity: 20 units/s
- Planet mass: Varies by planet size (affects gravity strength)
- Orb collection radius: 2 units
- No collision with planets (pass through with visual feedback)

## Interaction Specification

### Controls
- **Mouse/Touch**: Position determines thrust direction
- **Hold Left Click / Touch**: Apply thrust in cursor direction
- **Release**: Drift with current momentum
- **R Key**: Reset current level
- **Space**: Pause/unpause

### UI Elements
- Score display (top-left): Energy orbs collected
- Level display (top-right): Current level
- Thrust indicator: Visual line from ship to cursor
- Velocity indicator: Small bar showing current speed

### Game Flow
1. Player starts near a planet with orbital velocity
2. Navigate using thrust to reach energy orbs
3. Use gravity assists to conserve fuel/momentum
4. Collect all orbs to complete level
5. Progress to next level with increased difficulty

## Audio Specification

### Tone.js Integration
- **Engine Sound**: Low oscillator when thrusting (sawtooth wave, ~80Hz)
- **Orb Collection**: Bright arpeggio (triangle wave, ascending)
- **Gravity Assist**: Subtle whoosh (filtered noise)
- **Level Complete**: Chord progression (major chord stabs)
- **Ambient**: Subtle space drone (low sine wave with LFO)

## Level Design

### Level 1: Tutorial
- 1 small planet, 3 orbs in easy-to-reach positions
- Teaches basic thrust and gravity

### Level 2: Slingshot
- 2 planets, 5 orbs requiring gravity assists
- Introduces orbital mechanics

### Level 3: Asteroid Field
- 3 planets of varying sizes, 7 orbs
- Multiple gravity wells create complex trajectories

### Level 4: Gauntlet
- 4 planets, 10 orbs, tight timing windows
- Requires precise trajectory planning

## Acceptance Criteria

1. ✅ Ship responds to mouse-controlled thrust
2. ✅ Gravity from planets affects ship trajectory
3. ✅ Energy orbs can be collected with visual/audio feedback
4. ✅ At least 4 playable levels with progression
5. ✅ Score and level display updates correctly
6. ✅ Visual style matches spec (wireframe, neon, starfield)
7. ✅ Audio plays on interactions (Tone.js)
8. ✅ Game runs smoothly at 60fps on modern browsers
9. ✅ Single HTML file with all assets embedded or CDN-linked
