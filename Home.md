# Shadow Escape

A mysterious journey through the shadows to find your way back home.

## Game Overview

Shadow Escape is an atmospheric narrative-driven game where players navigate through a shadowy dimension, making choices that affect their journey back to their own world. The game features a unique first-person perspective storytelling approach, where players must carefully choose their path while maintaining their light energy.

## Core Mechanics

### Light System
- Players start with 3 light bars (represented by stars)
- Each wrong choice depletes one light bar
- Game over occurs when all light is depleted
- Light bars are displayed as stars in the top-right corner

### Navigation
- Three possible directions at each junction: LEFT, RIGHT, FORWARD
- Each level has one correct path
- Wrong choices trigger shadow guard appearances
- Correct choices progress to the next level

### Level Structure
1. **Intro Sequence**
   - First-person narrative introduction
   - Black background with white text
   - Skip option available (Press 'S')

2. **Title Screen**
   - Static background (startBG.tiff)
   - "Press any key to start" prompt

3. **Level Progression**
   - Level 1: Introduction to mechanics
   - Level 2: Increased tension with shadow guards
   - Level 3: Final challenge before the portal

4. **Victory Sequence**
   - Animated portal (7-frame animation)
   - Success message

5. **Game Over Screen**
   - Static failure background
   - Game over message

## Visual Assets

### Background Images
- `startBG.tiff`: Title screen background
- `1.tiff`: Level 1 background with built-in text box
- `2.tiff`: Level 2 background with built-in text box
- `3.tiff`: Level 3 background with built-in text box
- `failbg.tiff`: Game over screen

### Portal Animation
- 7 frames of portal animation (portal1.jpeg through portal7.jpeg)

## Narrative Elements

### Intro Text
```
"Where am I?"
"I touched that shiny star..."
"The next thing I know I ended up here in pitch black."
"I have to look for my parents and go back to my dimension!"
```

### Level Hints
#### Level 1
- "The path ahead splits into three..."
- "Which way should I go?"
- "I feel a strange pull to the right..."

#### Level 2
- "The shadows seem to be watching..."
- "I need to be careful with my choices."
- "Something tells me to move forward..."

#### Level 3
- "This feels like the final stretch..."
- "The portal must be close now."
- "I should go left, I can feel it..."

## Technical Implementation

### Game States
- INTRO_NARRATION
- TITLE_SCREEN
- PLAYING
- GAME_OVER
- VICTORY

### Controls
- Arrow keys for navigation
- 'S' key to skip intro
- Any key to start game

## Future Enhancements (Roadmap)

### Phase 1: Core Gameplay
- [x] Basic game structure
- [x] Level progression
- [x] Light system
- [x] Basic animations

### Phase 2: Visual Polish
- [ ] Enhanced shadow guard animations
- [ ] Improved portal effects
- [ ] Transition animations between levels
- [ ] Particle effects for light/dark interactions

### Phase 3: Content Expansion
- [ ] Additional levels
- [ ] More narrative elements
- [ ] Environmental storytelling
- [ ] Hidden collectibles

### Phase 4: Quality of Life
- [ ] Save system
- [ ] Settings menu
- [ ] Tutorial system
- [ ] Accessibility options

## Development Notes

### Current Focus
- Implementing core gameplay mechanics
- Polishing visual assets
- Refining narrative elements

### Known Issues
- None currently documented

### Planned Fixes
- None currently documented

## Contributing

This is a personal project, but suggestions and feedback are welcome through issues and pull requests.

## License

All rights reserved. This project and its assets are not open for public use or distribution.