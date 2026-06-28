DreamBloom is a cozy, pastel productivity dashboard that helps you plan tasks, track progress, build streaks, unlock achievements, and grow a virtual flower garden as you complete your goals.

It is built as a single-page HTML, CSS, and JavaScript app with animated ambience, a friendly companion, wellness tools, and soft focus features.

---

## ✨ Features

- 📝 **Task planner** with lists for Today, Weekend, Weekly Goals, Monthly Goals, Priority, and Completed tasks
- 🔍 **Task search and filtering** by category
- 🌷 **Custom task creation** with title, description, due time, duration, priority, list, emoji category, color tag, reminder, and repeat options
- 🎯 **Progress ring** showing today’s completion percentage
- 💌 **Daily quote** for motivation
- 📆 **Mini calendar** with the current month
- 🌤️ **Decorative weather card** for visual ambience
- ⏳ **Pomodoro-style focus timer**
- 🌼 **Flower garden rewards** that grow as tasks are completed
- 🐾 **Companion selector** with cute animal mascots
- 🔥 **Daily, weekly, and monthly streak tracking**
- 🏆 **Achievements** for milestones like first task, streaks, and total completions
- 🪴 **Wellness journal** with mood, habits, gratitude, and notes
- 🎨 **Atmosphere settings** with multiple background themes
- 🔊 **Ambient sound options** generated with the Web Audio API
- 🌙 **Light/dark theme toggle**
- 🎉 **Celebration overlays, reward popups, and toast messages**

---

## 🛠️ Tech Stack

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**
- **Google Fonts**: Caveat, Quicksand, Nunito
- **Web Audio API** for synthesized ambient sounds
- **Browser storage API** for saving app state

No frameworks, build tools, or package managers are required.

---

## 📁 Project Structure

```text
DreamBloom/
├── dreambloom.html      # Main single-file app
└── README.md            # Project documentation
```

For GitHub Pages, you can rename `dreambloom.html` to `index.html`.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/dreambloom.git
cd dreambloom
```

### 2. Open the app

Open `dreambloom.html` directly in your browser.

```bash
# macOS
open dreambloom.html

# Windows
start dreambloom.html

# Linux
xdg-open dreambloom.html
```

You can also run it with a simple local server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/dreambloom.html
```

---

## 🌐 Deploying to GitHub Pages

1. Rename `dreambloom.html` to `index.html`.
2. Push the project to GitHub.
3. Go to **Settings → Pages** in your repository.
4. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Save and open your GitHub Pages URL.

---

## ⚠️ Storage Note

The current app saves data using `window.storage`.

If you deploy this as a normal static website and `window.storage` is not available, replace the storage functions with `localStorage`.

Example fallback:

```js
async function saveState(){
  localStorage.setItem(STORE_KEY, JSON.stringify(state));
}

async function loadState(){
  const saved = localStorage.getItem(STORE_KEY);
  if(saved){
    state = Object.assign(state, JSON.parse(saved));
  }
}
```

---

## 🎮 How to Use

1. Click **Start Planning** on the landing screen.
2. Add tasks using the **+ Add Task** button.
3. Choose a list, priority, icon, color tag, reminder, and repeat setting.
4. Complete tasks to earn blooms, stars, petals, and coins.
5. Watch your progress ring, streaks, achievements, and garden update.
6. Use the focus timer when you want to work in a focused session.
7. Log mood, habits, gratitude, or notes in the wellness journal.
8. Customize the atmosphere with themes, companions, and ambient sounds.

---

## 🎨 Customization Ideas

- Add real weather data with a weather API
- Replace emoji graphics with custom SVG illustrations
- Add user accounts or cloud sync
- Add drag-and-drop task ordering across lists
- Add deadline notifications
- Add export/import for tasks and wellness journal entries
- Add more companions, themes, sounds, and achievement badges

---

## 📸 Screenshots

Add screenshots here after deploying or capturing the app locally.

```md
![DreamBloom Dashboard](screenshots/dashboard.png)
```

---

## 🤝 Contributing

Contributions are welcome!

To contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your updates.
5. Open a pull request.

---

## 📄 License

This project is open source and available under the **MIT License**.

---

## 🌸 Credits

Made with care for calm planning, gentle focus, and blooming productivity.
