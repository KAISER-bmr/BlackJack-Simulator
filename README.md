# 🎲 Blackjack Simulator for Gambling Awareness

[![Python Version](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Educational](https://img.shields.io/badge/purpose-educational-orange.svg)]()
[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Platform](https://img.shields.io/badge/platform-windows%20%7C%20linux%20%7C%20macos-lightgrey.svg)]()
[![Gambling Awareness](https://img.shields.io/badge/gambling-awareness-red.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

> **A Python-based Blackjack game designed to simulate gambling in a safe, controlled environment. This project aims to raise awareness about gambling risks while providing an engaging way to learn the rules of Blackjack.**

---

## 👨‍🎓 Project Information

- **Author:** Prathamesh Chaumwal
- **Division:** B
- **Roll No:** 16
- **Batch:** B1
- **Institution:** [Your College/University Name]
- **Academic Year:** 2024-2025

---

## 📖 Project Overview

This interactive Blackjack simulator provides a realistic casino experience without real financial risk. Players start with a virtual balance of **$5,000** and can practice their Blackjack skills while learning about the potential dangers of gambling addiction.

### 🎯 Educational Goals

- Demonstrate how quickly money can be lost in gambling
- Teach proper Blackjack strategy in a risk-free environment
- Raise awareness about responsible gaming practices
- Provide statistical insights into gambling outcomes

---

## 🃏 Game Rules

### Objective
Get as close to **21** as possible without going over (busting). Beat the dealer's hand to win!

### Card Values
| Card | Value |
|------|-------|
| **Ace (A)** | 1 or 11 points |
| **Kings, Queens, Jacks (K, Q, J)** | 10 points |
| **Number Cards (2-10)** | Face value |

### Player Actions
- **Hit (H):** Draw another card from the deck
- **Stand (S):** Keep your current hand and end your turn
- **Double Down (D):** Double your bet, receive exactly one more card, then stand

### Dealer Rules
- Dealer must hit on 16 or less
- Dealer must stand on 17 or higher
- Dealer's second card is hidden until player stands

### Winning Conditions
- **Blackjack:** Ace + 10-value card (21 in two cards) - typically pays 3:2
- **Win:** Hand closer to 21 than dealer without busting
- **Push:** Same value as dealer (bet returned)
- **Bust:** Hand exceeds 21 (automatic loss)

---

## 🚀 Features

### Core Gameplay
- ✅ Full 52-card deck with all four suits (♥ ♦ ♠ ♣)
- ✅ Beautiful ASCII art card display
- ✅ Realistic betting system with $5,000 starting balance
- ✅ All standard Blackjack actions (Hit, Stand, Double Down)
- ✅ Authentic dealer AI following casino rules

### Educational Features
- 📊 Real-time balance tracking
- 📉 Loss/win statistics
- ⚠️ Gambling awareness messages
- 🎓 Rule explanations and tips
- 🔔 Bankruptcy warnings and recovery information

### Technical Features
- 🎨 Clean, user-friendly interface
- 🔄 Automatic deck reshuffling
- 💾 Session statistics tracking
- ⚡ Fast, responsive gameplay
- 🐍 Pure Python implementation (no external dependencies)

---

## 🛠️ Requirements

### System Requirements
- **Python:** 3.6 or higher
- **Operating System:** Windows, macOS, or Linux
- **Terminal:** Any terminal with UTF-8 support for card suits

### Dependencies
**No external packages required!** This project uses only Python standard library:
- `random` - for card shuffling
- `sys` - for system operations
- Built-in data structures

---

## ⚡ Quick Start

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/blackjack-simulator.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd blackjack-simulator
   ```

3. **Run the game:**
   ```bash
   python blackjack.py
   ```

### First-Time Setup
No configuration needed! Just run the script and start playing.

---

## 🎮 How to Play

### Starting a Game
1. Run the script: `python blackjack.py`
2. Enter your bet amount when prompted
3. Receive your two cards (dealer gets one face-up, one face-down)
4. Decide your action: Hit (H), Stand (S), or Double Down (D)

### Example Gameplay
```
💰 Current Balance: $5000
💵 Enter your bet: 100

YOUR HAND:
┌─────────┐ ┌─────────┐
│ K    ♠  │ │ 7    ♥  │
│         │ │         │
│    ♠  K │ │    ♥  7 │
└─────────┘ └─────────┘
Total: 17

DEALER'S HAND:
┌─────────┐ ┌─────────┐
│ 10   ♦  │ │ ? ? ? ? │
│         │ │ ? ? ? ? │
│    ♦  10│ │ ? ? ? ? │
└─────────┘ └─────────┘

[H]it, [S]tand, or [D]ouble Down?
```

### Tips for Success
- 💡 Stand on 17 or higher against dealer's 2-6
- 💡 Hit on 12-16 when dealer shows 7 or higher
- 💡 Always split Aces and 8s
- 💡 Never split 10s or 5s
- 💡 Double down on 11 when dealer shows 2-10

---

## 📊 Project Structure

```
blackjack-simulator/
│
├── blackjack.py          # Main game file
├── README.md             # This file
├── LICENSE               # MIT License
├── .gitignore           # Git ignore rules
│
├── screenshots/          # Game screenshots
│   ├── 01_game_start.png
│   ├── 02_gameplay.png
│   ├── 03_win_screen.png
│   ├── 04_bust_screen.png
│   └── 05_awareness_message.png
│
└── docs/                 # Additional documentation
    ├── rules.md
    └── strategy_guide.md
```

---

## 📸 Screenshots

### Game Start
*Coming Soon - Screenshot of the initial game screen*

### Gameplay
*Coming Soon - Screenshot showing an active game with cards displayed*

### Win Screen
*Coming Soon - Screenshot of a winning hand*

### Gambling Awareness Message
*Coming Soon - Screenshot showing the educational awareness message*

---

## 🎓 Learning Outcomes

By playing this simulator, users will:

1. **Understand Blackjack mechanics** - Learn the complete rule set and winning strategies
2. **Experience gambling dynamics** - See how quickly money can be won or lost
3. **Recognize risk patterns** - Observe the house edge in action
4. **Practice bankroll management** - Learn to set limits and manage virtual funds
5. **Develop awareness** - Understand the psychological aspects of gambling

---

## ⚠️ Gambling Awareness

### Important Reminders

> **This is a simulation only.** Real gambling involves:
> - Actual financial risk and potential loss
> - Psychological addiction potential
> - Negative impacts on mental health and relationships
> - Legal and social consequences

### Warning Signs of Problem Gambling
- Spending more money or time than you can afford
- Gambling to escape problems or relieve anxiety
- Lying about gambling activities
- Borrowing money to gamble
- Neglecting responsibilities

### Get Help
If you or someone you know has a gambling problem, contact:
- **National Problem Gambling Helpline:** 1-800-522-4700
- **Website:** [www.ncpgambling.org](https://www.ncpgambling.org)
- **International:** Find local resources at [www.begambleaware.org](https://www.begambleaware.org)

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

### Ideas for Contributions
- Add split functionality for pairs
- Implement insurance bets
- Create a GUI version using Tkinter or PyQt
- Add multiplayer support
- Implement card counting detection
- Add more comprehensive statistics and graphs
- Create difficulty levels (Easy/Medium/Hard)
- Add sound effects
- Implement save/load game functionality
- Create leaderboard system

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

You are free to:
- ✅ Use this project for personal learning
- ✅ Modify and distribute
- ✅ Use in academic projects
- ✅ Contribute improvements

---

## 🐛 Known Issues

- None reported yet! If you find a bug, please open an issue.

---

## 🗺️ Roadmap

### Version 1.0 (Current)
- ✅ Basic Blackjack gameplay
- ✅ Hit, Stand, Double Down
- ✅ ASCII card display
- ✅ Betting system

### Version 2.0 (Planned)
- ⏳ Split functionality
- ⏳ Insurance bets
- ⏳ Multiple decks
- ⏳ Statistics dashboard

### Version 3.0 (Future)
- 🔮 GUI interface
- 🔮 Save game progress
- 🔮 Achievements system
- 🔮 Multiplayer mode

---

## 🙏 Acknowledgments

- Inspired by traditional casino Blackjack rules
- Created for educational purposes at [Your Institution Name]
- Thanks to the Python community for excellent documentation
- Special thanks to gambling awareness organizations
- ASCII art inspired by terminal gaming enthusiasts

---

## 📧 Contact

**Prathamesh Chaumwal**
- 📧 Email: prathamesh.chaumwal@example.com
- 🐙 GitHub: [@prathameshchaumwal](https://github.com/your-username)
- 💼 LinkedIn: [Prathamesh Chaumwal](https://linkedin.com/in/yourprofile)
- 🎓 Division B | Roll No: 16 | Batch B1

**For Project Queries:**
- Open an issue on GitHub
- Email with subject: "Blackjack Simulator Query"

---

## 🌟 Show Your Support

If this project helped you learn about Blackjack or gambling awareness, please consider:

- ⭐ **Star this repository** - Show your appreciation
- 🐛 **Report bugs** - Help improve the project
- 💡 **Suggest features** - Share your ideas
- 📢 **Share** - Help others learn about gambling awareness
- 🤝 **Contribute** - Make it even better

---

## 📚 Additional Resources

### Learn More About Blackjack
- [Wizard of Odds - Blackjack](https://wizardofodds.com/games/blackjack/) - Strategy and odds
- [Blackjack Basic Strategy Charts](https://www.blackjackapprenticeship.com/blackjack-strategy-charts/) - Visual guides
- [Wikipedia - Blackjack](https://en.wikipedia.org/wiki/Blackjack) - Complete game history

### Responsible Gaming
- [Gamblers Anonymous](https://www.gamblersanonymous.org/) - Support group
- [National Council on Problem Gambling](https://www.ncpgambling.org/) - Resources
- [BeGambleAware](https://www.begambleaware.org/) - International support

### Python Learning
- [Python Official Documentation](https://docs.python.org/3/) - Learn Python
- [Real Python](https://realpython.com/) - Tutorials
- [Python for Beginners](https://www.python.org/about/gettingstarted/) - Getting started

---

## 📊 Project Statistics

- **Lines of Code:** ~500
- **Development Time:** 2 weeks
- **Language:** Python 3
- **Type:** Educational Console Game
- **Difficulty Level:** Beginner to Intermediate

---

## ❓ FAQ

**Q: Is this real gambling?**  
A: No, this is a simulation using virtual currency for educational purposes only.

**Q: Can I win real money?**  
A: No, all winnings are virtual and have no real-world value.

**Q: What if I run out of money in the game?**  
A: You'll see an awareness message and can restart with a fresh $5,000 balance.

**Q: Can I contribute to this project?**  
A: Absolutely! Check the Contributing section above.

**Q: Is this suitable for all ages?**  
A: While the game is educational, parental guidance is recommended for younger players due to gambling themes.

---

<p align="center">
  <b>🎯 Remember: The house always wins in the long run. Play responsibly!</b>
</p>

---

<p align="center">
  Made with ❤️ for educational purposes by Prathamesh Chaumwal
</p>

<p align="center">
  <b>Division B | Roll No: 16 | Batch B1</b>
</p>

---

<p align="center">
  If this project helped you, give it a ⭐!
</p>

<p align="center">
  <a href="https://github.com/your-username"><img src="https://img.shields.io/github/followers/your-username?style=social" alt="GitHub followers"></a>
  <a href="https://github.com/your-username/blackjack-simulator"><img src="https://img.shields.io/github/stars/your-username/blackjack-simulator?style=social" alt="GitHub stars"></a>
</p>
