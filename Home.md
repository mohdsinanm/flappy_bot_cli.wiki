# Flappy Bot CLI - Complete Documentation

## Home

Welcome to the **Flappy Bot CLI** Wiki! This comprehensive guide will help you understand, install, and play the Flappy Bot game.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [How to Play](#how-to-play)
6. [Game Mechanics](#game-mechanics)
7. [Controls](#controls)
8. [Scoring System](#scoring-system)
9. [Troubleshooting](#troubleshooting)
10. [Contributing](#contributing)
11. [License](#license)

---

## Introduction

**Flappy Bot CLI** is a fun and engaging text-based game inspired by the classic Flappy Bird. Built entirely for the command line interface, this game brings nostalgic gameplay to your terminal with emoji characters and simple keyboard controls.

Players control a bot character as it navigates through obstacles, collecting extra lives and score multipliers. The objective is to survive as long as possible while achieving the highest score.

---

## Features

✨ **Key Features:**

- **Playable Character**: Control a bot represented by an emoji
- **Collectibles**: Gather extra lives (❤️) and score multipliers (❌) to enhance your gameplay
- **Simple Controls**: Use the keyboard to jump and stop the game
- **Game Over Conditions**: The game ends when the player runs out of lives or collides with obstacles or boundaries
- **Score Tracking**: Keep track of your score as you collect items
- **Text-Based Graphics**: Enjoy retro-style CLI graphics
- **Lightweight**: Runs entirely in your terminal with minimal dependencies

---

## Requirements

### System Requirements

- **Operating System**: Windows , linux
- **Python**: Python 3.6 or higher
- **Terminal**: Command Prompt or PowerShell

### Python Dependencies

The game requires the following Python packages (automatically installed via requirements.txt):

- Standard library modules for terminal manipulation
- Additional dependencies as specified in `requirements.txt`

---

## Installation

Follow these simple steps to get Flappy Bot CLI running on your machine:

### Step 1: Clone the Repository

```bash
git clone https://github.com/mohdsinanm/flappy_bot_cli
```

### Step 2: Navigate to the Directory

```bash
cd flappy_bot_cli
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Game

```bash
python flappy_bird/__main__.py
```

---

## How to Play

### Starting the Game

1. Open your terminal (Command Prompt or PowerShell on Windows)
2. Navigate to the `flappy_bot_cli` directory
3. Run the command: `python flappy_bird/__main__.py`
4. The game will start immediately

### Objective

- Navigate your bot through the obstacles
- Collect hearts (❤️) for extra lives
- Collect multipliers (❌) to increase your score
- Avoid hitting obstacles or boundaries
- Survive as long as possible and achieve the highest score

---

## Game Mechanics

### The Bot Character

Your character is represented by an emoji that moves through the game world. The bot continuously moves forward, and you control its vertical movement.

### Obstacles

Obstacles appear throughout the game, creating gaps that your bot must navigate through. Collision with any obstacle results in losing a life.

### Collectibles

**Extra Lives (❤️)**
- Increases your life count
- Allows you to survive more collisions
- Appears randomly throughout the game

**Score Multipliers (❌)**
- Boosts your score when collected
- Helps you achieve higher scores faster
- Strategic collection can significantly increase your final score

### Lives System

- You start with a certain number of lives
- Each collision with obstacles or boundaries costs one life
- Collect hearts to gain additional lives
- Game ends when you run out of lives

---

## Controls

The game uses simple keyboard controls:

| Key | Action |
|-----|--------|
| **Space** or **Up Arrow** | Make the bot jump |
| **ESC** or **Q** | Quit the game |

### Control Tips

- Timing is everything - press jump at the right moment
- Don't spam the jump button - measured jumps work best
- Practice makes perfect - learn the jump height and timing

---

## Scoring System

Your score increases as you:

1. **Survive longer** - Time-based scoring
2. **Pass through obstacles** - Points for each obstacle cleared
3. **Collect multipliers** - Bonus points from ❌ items

### High Score

- The game tracks your current score during gameplay
- Try to beat your personal best with each playthrough
- Challenge friends to see who can achieve the highest score

---

## Troubleshooting

### Common Issues

**Game doesn't start**
- Ensure Python 3.6+ is installed: `python --version`
- Verify all dependencies are installed: `pip install -r requirements.txt`
- Check that you're in the correct directory

**Display issues**
- Make sure your terminal supports emoji rendering
- Try using Windows Terminal for better emoji support
- Adjust your terminal font settings if characters appear incorrectly

**Performance issues**
- Close other resource-intensive applications
- Ensure your terminal window has focus
- Try running the game in a native command prompt

**Controls not responding**
- Make sure the terminal window is active and in focus
- Check that your keyboard is working properly
- Try restarting the game

---

## Contributing

We welcome contributions to Flappy Bot CLI! Here's how you can help:

### How to Contribute

1. **Fork the repository** on GitHub
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** and test thoroughly
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
5. **Push to the branch**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**

### Contribution Ideas

- Implement difficulty levels
- Add sound effects
- Create a leaderboard system
- Improve graphics and animations
- Add new collectible types
- Implement power-ups
- Add customizable themes

### Code Guidelines

- Follow PEP 8 style guidelines for Python code
- Write clear, descriptive commit messages
- Add comments for complex logic
- Test your changes before submitting

---

## License

This project is open source. Please check the repository for license information.

---

## Credits

**Developer**: [mohdsinanm](https://github.com/mohdsinanm)

**Inspiration**: Classic Flappy Bird game

---

## Contact & Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/mohdsinanm/flappy_bot_cli/issues)
- **Repository**: [https://github.com/mohdsinanm/flappy_bot_cli](https://github.com/mohdsinanm/flappy_bot_cli)

---

## Version History

Check the repository's commit history and releases for version information and updates.

---

**Happy Gaming! 🎮**

May your bot fly high and your score soar higher!