# Brawl Fighter - Brawlhalla-Style Fighting Game

A 2D platform fighter inspired by Brawlhalla, built with HTML5 Canvas and JavaScript. Features multiple unique characters, special abilities, local multiplayer, and engaging combat mechanics.

## 🎮 How to Play

### Getting Started
1. Open `brawlhalla-game.html` in your web browser
2. Click "Start Battle" from the main menu
3. Each player selects a character
4. Fight on various platforms until one player is defeated!

### Game Modes
- **Local Multiplayer**: Two players on the same keyboard

## ⚔️ Characters

### 🗡️ Warrior
- **Health**: 100 | **Speed**: Medium | **Damage**: 20
- **Special**: Sword Spin - Area attack around the warrior
- **Playstyle**: Balanced fighter good for beginners

### 🏹 Archer  
- **Health**: 80 | **Speed**: Fast | **Damage**: 25
- **Special**: Arrow Rain - Multiple arrows fall from the sky
- **Playstyle**: Ranged combat specialist

### 🔮 Mage
- **Health**: 70 | **Speed**: Slow | **Damage**: 30
- **Special**: Fireball - Projectile that travels horizontally
- **Playstyle**: High damage, glass cannon

### 🗡️ Assassin
- **Health**: 60 | **Speed**: Very Fast | **Damage**: 35
- **Special**: Shadow Strike - Teleports behind enemy and attacks
- **Playstyle**: High risk, high reward

### 🛡️ Tank
- **Health**: 150 | **Speed**: Slow | **Damage**: 15
- **Special**: Shield Bash - Powerful close-range attack
- **Playstyle**: Defensive, high survivability

### 🥷 Ninja
- **Health**: 75 | **Speed**: Fast | **Damage**: 28
- **Special**: Smoke Bomb - Creates cover and confusion
- **Playstyle**: Agile and unpredictable

## 🎯 Controls

### Player 1 (Left Side)
- **Movement**: WASD keys
- **Attack**: F key
- **Special**: G key  
- **Shield**: R key

### Player 2 (Right Side)
- **Movement**: Arrow keys
- **Attack**: L key
- **Special**: K key
- **Shield**: O key

## 🎪 Game Mechanics

### Combat System
- **Basic Attacks**: Deal base damage and knockback
- **Special Abilities**: Unique moves with cooldowns
- **Shielding**: Reduces damage by 70% and knockback
- **Knockback**: Players are pushed away when hit
- **Hitstun**: Brief period where player cannot act after being hit
- **Invulnerability**: Short protection after taking damage

### Platform Physics
- **Gravity**: All characters fall naturally
- **Jumping**: Variable jump height based on character
- **Platform Types**: 
  - Solid platforms (can't jump through)
  - Drop-through platforms (can jump up through)
  - Boundaries (invisible walls)

### Victory Conditions
- Reduce opponent's health to 0
- Knock opponent off the stage (fall damage)
- Last player standing wins

## 🎨 Features

### Visual Effects
- **Particle Systems**: Hit effects, special ability visuals
- **Health Bars**: Real-time health display
- **Character Icons**: Unique visual representation
- **Shield Effects**: Visual feedback for defensive play
- **Damage Flash**: Invulnerability indicator

### Stage Design
- **Multi-level Platforms**: Various heights for strategic play
- **Boundaries**: Prevent infinite movement
- **Blast Zones**: Areas that cause instant defeat

### User Interface
- **Main Menu**: Game start and controls
- **Character Select**: Choose your fighter
- **In-game UI**: Health bars and player names
- **Visual Polish**: Modern gradients and effects

## 🛠️ Technical Details

### Built With
- **HTML5 Canvas**: For rendering and graphics
- **Vanilla JavaScript**: Game engine and logic
- **CSS3**: UI styling and animations
- **Local Storage**: Settings persistence (planned)

### Architecture
- **Game Loop**: 60fps update and render cycle
- **Entity System**: Players, projectiles, particles
- **Collision Detection**: AABB collision system
- **State Management**: Menu, character select, gameplay states

### Performance
- **Optimized Rendering**: Efficient canvas operations
- **Memory Management**: Automatic cleanup of expired entities
- **Responsive Design**: Adapts to different screen sizes

## 🔧 Development

### File Structure
```
brawlhalla-game.html    # Main game file with HTML and CSS
game.js                 # Complete JavaScript game engine
README.md               # This documentation
```

### Extending the Game
- **Add Characters**: Modify `characterTypes` object in `game.js`
- **New Abilities**: Add cases to `performSpecial()` method
- **Custom Stages**: Modify `platforms` array
- **Visual Effects**: Add particle types and animations

## 🎯 Gameplay Tips

### For Beginners
1. Start with the **Warrior** - balanced stats make learning easier
2. Master basic movement before trying special abilities
3. Use platforms to your advantage - higher ground = better position
4. Shield when opponent uses special abilities

### Advanced Strategies
1. **Combo Attacks**: Chain basic attacks with specials
2. **Platform Control**: Dominate key platform positions
3. **Ability Timing**: Learn cooldowns and punish mistakes
4. **Edge Guarding**: Prevent opponents from recovering to stage

### Character-Specific Tips
- **Archer**: Keep distance and use projectiles
- **Mage**: High damage but fragile - play carefully
- **Assassin**: High mobility, strike fast and retreat
- **Tank**: Absorb damage and control space
- **Ninja**: Unpredictable movement patterns

## 🏆 Game Balance

The game is designed with rock-paper-scissors style balance:
- **Fast characters** beat **slow characters** with mobility
- **High damage** beats **fast characters** with burst potential  
- **Tanky characters** beat **high damage** with survivability

## 🔄 Future Enhancements

Potential additions for expanded gameplay:
- **Items and Weapons**: Temporary power-ups
- **More Characters**: Additional unique fighters
- **Stage Hazards**: Environmental dangers
- **Tournament Mode**: Bracket-style competitions
- **Online Multiplayer**: Network play support
- **Custom Controls**: Remappable keys
- **Sound Effects**: Audio feedback and music

## 📜 License

This is a demonstration project inspired by Brawlhalla. Built for educational and entertainment purposes.

---

**Ready to brawl?** Open the game and show your fighting skills! 🥊