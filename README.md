# No Excuses - Progress Tracker PWA

A 75 Hard-style progress tracking app that you can install on your phone like a native app!

## 📱 How to Install on Your Phone

### Option 1: Using GitHub Pages (Easiest)

1. **Upload files to GitHub:**
   - Create a new repository on GitHub
   - Upload `index.html`, `manifest.json`, and `sw.js`
   - Go to Settings → Pages
   - Enable GitHub Pages from main branch
   - Wait a few minutes for deployment

2. **Install on your phone:**
   - Open the GitHub Pages URL in your mobile browser
   - Follow the installation steps below for your device

### Option 2: Using a Simple Web Server

1. **Host the files:**
   - Use any web hosting service (Netlify, Vercel, Neocities, etc.)
   - Or use Python: `python -m http.server 8000`
   - Access via your local network

2. **Install on your phone:**
   - Open the URL in your mobile browser
   - Follow the installation steps below

## 📲 Installation Steps by Device

### Android (Chrome/Edge/Samsung Internet)

1. Open the app URL in Chrome
2. Tap the **menu (⋮)** in the top right
3. Tap **"Install app"** or **"Add to Home screen"**
4. Confirm the installation
5. The app icon will appear on your home screen!

**Alternative:** Look for a banner at the bottom saying "Add No Excuses to Home screen"

### iPhone/iPad (Safari)

1. Open the app URL in Safari
2. Tap the **Share button** (square with arrow pointing up)
3. Scroll down and tap **"Add to Home Screen"**
4. Name it "No Excuses" (or whatever you like)
5. Tap **"Add"**
6. The app icon will appear on your home screen!

**Note:** PWAs must be installed through Safari on iOS (not Chrome)

## ✨ Features

- **📊 Track Daily Progress** - Check off tasks as you complete them
- **🔥 Streak Counter** - See how many consecutive days you've maintained
- **⚠️ Strict Reset Logic** - Miss ANY task = streak resets to ZERO
- **💾 Offline Support** - Works without internet after installation
- **📱 Native Feel** - Looks and feels like a real app
- **🎨 Dark Theme** - Easy on the eyes, motivational design

## 🎯 How to Use

1. **Setup:**
   - Name your challenge (e.g., "75 Hard", "30 Day Challenge")
   - Add your daily rules/tasks (e.g., "Workout 45 mins", "Drink 1 gallon water")
   - Start your challenge

2. **Daily Tracking:**
   - Open the app each day
   - Check off each task as you complete it
   - Complete ALL tasks to maintain your streak

3. **The Rules:**
   - Complete ALL tasks every single day
   - Miss even ONE task? Your streak resets to 0 the next day
   - No excuses, no shortcuts

## 🛠️ Technical Details

- **Pure HTML/CSS/JavaScript** - No frameworks required
- **Progressive Web App (PWA)** - Installable and offline-capable
- **LocalStorage** - Data persists on your device
- **Responsive Design** - Works on all screen sizes
- **Zero dependencies** - Self-contained, no external libraries

## 🔧 Troubleshooting

**"Add to Home Screen" option not showing?**
- Make sure you're using HTTPS (required for PWA)
- On iOS, must use Safari (not Chrome)
- Try refreshing the page

**App not installing?**
- Clear your browser cache
- Make sure all files (index.html, manifest.json, sw.js) are in the same directory
- Check browser console for errors

**Data not saving?**
- Make sure you're not in Private/Incognito mode
- Check that LocalStorage is enabled in browser settings

## 📝 Files Included

- `index.html` - The main app file
- `manifest.json` - PWA configuration for installation
- `sw.js` - Service worker for offline functionality
- `README.md` - This file!

## 🚀 Quick Test

To test before installing:
1. Open `index.html` in any web browser
2. It will work immediately!
3. For mobile installation, it needs to be served over HTTPS

## 💡 Tips

- Set your rules realistically but challenging
- Check off tasks immediately after completing them
- Use the app daily to build the habit
- Share your streak with friends for accountability

---

**Remember:** No excuses. Complete all tasks or start over. That's the rule. 💪