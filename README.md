# Countdown Timer

A feature-rich countdown timer designed for instructors, speakers, and presentations. Clear, large display with smart visual warnings and persistent state management.

## ✨ Features

### 📺 **Large Display**
- **Responsive Design**: Timer size adjusts to 20% of screen width for maximum visibility
- **Clean Interface**: Dark theme with high contrast for easy reading from distance
- **Big Buttons**: Large, color-coded control buttons for easy operation

### ⏰ **Smart Timer Controls**
- **Start/Pause/Reset**: Full control over countdown with visual button states
- **Custom Duration**: Set minutes (0-999) and seconds (0-59) independently
- **Continue Function**: Resume from where you paused

### 🌈 **Visual Warning System**
- **Customizable Warning Time**: Set when color transition should begin (in seconds)
- **Gradual Color Change**: Background gradually shifts from dark to red as time runs out
- **Timer Text Evolution**: Text color changes from white to bright yellow-orange
- **Final Countdown**: Pulsing animation and bright red background in last 10 seconds
- **Time's Up**: Flash effect when countdown reaches zero

### 💾 **Persistent State Management**
- **Settings Memory**: Automatically saves minutes, seconds, and warning time settings
- **Resume on Refresh**: Countdown continues accurately even after page refresh
- **Pause State Recovery**: Maintains paused state across browser sessions
- **Accurate Timing**: Uses system timestamps to prevent time manipulation

### 🔒 **Reliable Performance**
- **Refresh-Proof**: Cannot accelerate countdown by refreshing the page
- **Precise Calculation**: Always calculates from original start time for accuracy
- **Local Storage**: Works offline and in local file environments
- **Error Handling**: Graceful degradation if storage is unavailable

### 🎯 **Perfect for**
- **Classroom Teaching**: Large, visible timer for lecture segments
- **Presentations**: Professional countdown for speaking time
- **Meetings**: Time management for agenda items
- **Workshops**: Break timers and activity duration control

## 🚀 Quick Start

1. Open `index.html` in your browser
2. Set your desired minutes and seconds
3. Adjust warning time (when color change begins)
4. Click "Start" to begin countdown
5. Use "Pause" to temporarily stop, "Reset" to start over

## 🌐 GitHub Pages Deployment

This project includes automatic GitHub Pages deployment:

1. Go to your GitHub repository Settings → Pages
2. Set Source to "GitHub Actions"
3. Push to main branch - your timer will be automatically deployed
4. Access via your GitHub Pages URL

## 🛠️ Technical Details

- **Pure HTML/CSS/JavaScript**: No dependencies required
- **localStorage**: Persistent settings without server requirements
- **Responsive Design**: Works on all screen sizes
- **Modern Browser Support**: Uses ES6+ features

---

*Perfect for educators, speakers, and anyone who needs a reliable, visible countdown timer!*
