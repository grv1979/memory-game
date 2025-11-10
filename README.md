# 🎮 Memory Game

A beautiful, accessible Memory/Concentration card matching game built with vanilla JavaScript. Features smooth 3D flip animations, timer, scoring system, and multiple difficulty levels.

## ✨ Features

- **Two Grid Sizes**: Play on 4×4 (16 cards) or 6×6 (36 cards) grids
- **Smooth 3D Animations**: Cards flip with realistic 3D effects
- **Timer & Scoring**: Track your time and moves
- **Star Rating System**: Get rated based on efficiency (1-3 stars)
- **Best Score Tracking**: LocalStorage saves your best scores for each grid size
- **Fully Accessible**: 
  - Complete keyboard navigation (Tab, Enter, Space)
  - Screen reader announcements
  - ARIA labels and semantic HTML
- **Keyboard Shortcuts**: 
  - `R` - Restart game
  - `G` - Toggle grid size
  - `Esc` - Close modal
- **Responsive Design**: Works on desktop, tablet, and mobile
- **No Dependencies**: Pure HTML/CSS/JavaScript

## 🎯 How to Play

1. Click any card to flip it and reveal the symbol
2. Click another card to find its match
3. Match all pairs to win!
4. Try to complete the game in the fewest moves possible

## 🚀 Play Online

**[Play Now](https://grv1979.github.io/memory-game/)**

## 🛠️ Local Development

Simply open `index.html` in your browser, or use a local server:

```powershell
# Python
python -m http.server 8000

# Then open http://localhost:8000
```

## 📊 Rating System

- ⭐⭐⭐ **Excellent**: Completed within optimal moves
- ⭐⭐ **Good**: Completed with few extra moves
- ⭐ **Completed**: Finished the game

## 🎨 Features Breakdown

### Accessibility
- Full keyboard support with Tab navigation
- Enter/Space to flip cards
- ARIA live regions for screen reader announcements
- Semantic HTML structure
- High contrast visual design

### Visual Design
- Beautiful gradient backgrounds
- Smooth 3D card flip animations
- Responsive grid layout
- Emoji-based card symbols (no images required)
- Modern, clean UI

### Game Mechanics
- Match detection with visual feedback
- Timer starts on first move
- Move counter
- Win detection with modal
- Best score persistence per grid size
- Restart functionality

## 📄 License

MIT License - feel free to use and modify!

## 👨‍💻 Author

Created by [grv1979](https://github.com/grv1979)

---

**Enjoy the game!** 🎉