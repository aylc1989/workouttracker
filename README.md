# 🚀 REACH — Workout Tracker PWA

Reach your goals. A gamified workout tracking app built as a Progressive Web App (PWA) that installs directly on your Samsung Galaxy S24.

## Features

### Guided Workouts (v2)
- **Import from your trainer**: tap **+** next to *My Workouts*, paste the plan as text (or upload a `.txt`), check the preview, save. Headings like `WORKOUT A`, `Superset A (3 rounds)`, `Warm-up:`, `Finisher:` and lines like `A1. Goblet Squats: 10-12 reps`, `Plank: 30-45 seconds`, `Bench Press 4x8` are understood. One paste can hold several workouts.
- **Workout carousel**: swipe the Up Next card left or right to pick a workout; the Start button stays put and starts whichever one is showing. The list button beside **+** opens all workouts with a search box that matches workout names and the exercises inside them.
- **Gym mode**: tap **▶ START**. One set per screen in superset order, with the target, what you did last time, big − / + buttons for weight and reps, and one **DONE · NEXT** button. Timed steps get a timer. The screen stays awake.
- **Pause and resume**: progress is saved on every tap. Close the app mid-workout and a **RESUME** card is waiting on the home screen.
- **☰ step list**: jump to any set if a machine is taken, or skip a step.
- **Edit a workout**: open it, tap **Edit**, change the text. History stays attached to each exercise by name.
- **Finish**: the session is saved as one normal activity (calendar, stats, streaks and XP all count it) with every set attached.

### Strength Progress
- **Live PR alerts** when you beat your best weight, or your best reps at a weight. The first session of an exercise sets the baseline.
- **"Try more weight" nudge** when you hit the top of the rep range on every set last time.
- **Profile → Strength Progress**: best set, trend line and recent sessions for every lift.
- **Lifetime volume** with milestones from 10,000 up to 1,000,000.
- Pounds by default; switch to kilograms in Settings → Training.

### Quick Logging
- **3×2 category grid** on the home screen for instant logging
- **6 categories**: Cardio, Upper Body, Lower Body, Yoga & Stretch, Wellness, Other
- **Multi-category sessions** — select multiple categories (e.g. Cardio + Upper Body) and time splits evenly between them
- **Duration presets**: 15, 30, 45, 60, 90, 120 minutes

### Body Weight (v2.4)
- **Home card** with your latest weigh-in, the change over 30 days, a 30-day sparkline and how far you are from your goal.
- **Body Weight screen**: a 7-day average trend line over your daily weigh-ins (the average smooths out water-weight swings), changes over 7 days / 30 days / since you started, an optional goal line, and 30D / 90D / 1Y / All ranges.
- **Log weight** with big ±1 and ±0.1 buttons, prefilled with your last weigh-in. One entry per day; logging the same day again updates it. Back-date by changing the date.
- Uses the lb / kg setting; switching units converts your history.
- Three weigh-in achievements and a toast when you reach your goal.

### Nutrition (v2.2)
- **Today's Fuel** card on the home screen; tap it for the full day view with a calorie ring, protein / carbs / fat bars, each meal, and a 7-day chart.
- **Log food by hand** (name, kcal, P, C, F) or tap **Log again** on something you've had before.
- **AI estimates (optional)**: type what you ate in plain words, or add a photo, and Google's Gemini splits it into items with estimated calories and macros. Every number stays editable before you save. Estimates are approximate.
- **Favourites**: tap ☆ on any food item to save it. Saved foods appear as chips at the top of Log Food; tap to add them instantly, no AI call. Manage them in Settings → Favourite foods.
- **Remembered estimates**: typing something you've estimated (or saved, or logged) before fills in straight away without calling Gemini, using your corrected numbers if you edited them. Tap *Ask Gemini again* for a fresh estimate.
- **Daily targets** for calories and each macro (Settings → Nutrition, or the 🎯 button).
- Setup: create an API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and paste it into Settings → AI food estimates. The key stays in this browser only and is not written to backups. Meal text and photos you estimate are sent to Google. In Google Cloud you can restrict the key to your site's address (API key → *Website restrictions*) so it only works from your copy of the app.

### Themes (v2.1)
- **Mode**: Dark, true Black (for OLED screens) or Light
- **Colour**: Ember, Ocean, Forest, Violet, Crimson or Slate — Settings → Appearance

### Calendar
- **Category dots** under each date and a month summary (active days, workouts, time)
- **Heatmap view** — days with workouts are highlighted, brighter = more workouts
- **Tap a date** to see that day's activities, then use the **"+ Log Activity"** button to log directly for that date
- **Export to .ics** — download all workouts as a calendar file for Google Calendar

### Stats Dashboard
- **Weekly / Monthly / All-time** toggle
- Workout count, total minutes, current streak, best streak, avg per week, total XP
- **8-week trend** — minutes, workouts or volume lifted per week
- **Category breakdown** with visual bars
- **Focus balance** — Upper Body vs Lower Body, Cardio vs Wellness

### Stats tabs (v2.8)
Stats has four tabs, all following the Week / Month / All Time selector:
- **Workouts**: the original stats (counts, minutes, streaks, 8-week chart, categories, focus balance).
- **Strength**: volume lifted, sets, PRs, sessions, average volume per session, heaviest lift, lifts *ready to go heavier* (top of the rep range on every set last time), biggest weight gains, sets by muscle group, and recent PRs.
- **Body**: current weight, change and rate per week, 7-day average, range, weigh-in count, pace toward your goal, the trend line and weekly averages.
- **Fuel**: average calories and macros per logged day (today is left out until it's over), days logged, days on your calorie and protein targets, macro split, calories by meal, most-logged foods, and your average intake next to your weight trend.

### Gamification
- **XP system** — earn 10–60 XP per workout based on duration
- **Streak bonuses** — extra XP for maintaining 3/7/14/30+ day streaks
- **15 levels**: Beginner → Starter → Mover → Active → Committed → Dedicated → Disciplined → Warrior → Powerhouse → Champion → Elite → Legend → Mythic → Transcended → Immortal
- **30 achievements** across categories:
  - Workout milestones (1, 5, 10, 25, 50, 100, 250)
  - Streak achievements (3, 7, 14, 21, 30, 60, 100 days)
  - XP milestones (500, 1000, 2500, 5000)
  - Duration feats (Hour Power, Marathon Session, Time Lord, Time Master)
  - Variety (Well Rounded, Combo Master, Perfect Balance)
  - Special (Weekend Warrior, Early Bird, Night Owl, New Year Grind, Consistency King)
- **Milestone track** — visual progress toward 1/10/25/50/100/250/500 workouts
- **Weekly goals** — 4 rotating goals with progress bars on the home screen
- **This Week tracker** — visual dots showing which days you've been active
- **Level-up & achievement toasts** — pop-up notifications when you earn rewards
- **Guided-workout XP** — +1 XP per set (max 30), +5 per PR (max 25), +10 for finishing every step
- **Weekly streak** — consecutive weeks with at least N active days (N is set in Settings, default 3), so rest days never break it
- **15 more achievements** — guided workouts, mid-workout PRs, lifetime volume, weekly streaks
- **XP bar on the home screen** and a new weekly goal type: guided workouts per week

### Data
- All data stored locally on your device (localStorage) — no server, no account
- **Export/import** all data as JSON for backup
- **Share backup file** — opens the Android share sheet so you can send a copy to Drive, Gmail or Files. The file is a `.txt` (Chrome refuses to share `.json` files); Import Data reads it back.
- **Google Drive sync (optional)** — keeps one file, `reach-backup.json`, up to date in your Drive. See below.
- **Auto-migration** from previous GRIND app data
- **Reset** option to clear all data

### Google Drive sync setup (one time, about 5 minutes)
REACH has no server, so Google needs a free "Client ID" that says this app may save a file to your Drive. It asks only for the `drive.file` permission, which means REACH can see the one file it creates and nothing else.

1. On a computer, open [console.cloud.google.com](https://console.cloud.google.com) and create a project (any name).
2. **APIs & Services → Library** → enable **Google Drive API**.
3. **Google Auth Platform** → enter an app name and your email, choose **External**. Under **Audience**, press **Publish app** (apps left in Testing mode are limited to listed test users and can ask you to re-approve often).
4. **Clients → Create client** → **Web application** → add the **Authorized redirect URI** shown in the app (Settings → Set up Google Drive sync). For GitHub Pages it is `https://YOUR-USERNAME.github.io/workouttracker/`.
5. Copy the **Client ID**, paste it into the app, tap **Connect Google Drive** and sign in.

How it behaves:
- After you sign in, every save uploads by itself for about an hour (that is how long Google's permission lasts for an app with no server).
- After that, new changes wait. A **Drive sync paused** card appears on the home screen; one tap on **Sync** renews the sign-in and uploads.
- On a new phone, connect Drive and REACH offers to restore the backup instead of overwriting it.
- The same file is overwritten each time. Drive normally keeps earlier versions for a while (right-click the file → *File information → Manage versions*).

---

## 🚀 How to Get This on Your Galaxy S24

### Option A: GitHub Pages (Recommended — Free, 5 minutes)

1. **Create a GitHub account** (if you don't have one): https://github.com/signup

2. **Create a new repository**:
   - Go to https://github.com/new
   - Name it: `reach-tracker` (or whatever you like)
   - Set it to **Public**
   - Click **Create repository**

3. **Upload the files**:
   - Click **"uploading an existing file"** link
   - Drag & drop ALL 5 files:
     - `index.html`
     - `manifest.json`
     - `sw.js`
     - `icon-192.png`
     - `icon-512.png`
   - Click **Commit changes**

4. **Enable GitHub Pages**:
   - Go to **Settings** → **Pages** (in left sidebar)
   - Under "Source", select **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Click **Save**
   - Wait 1-2 minutes for deployment

5. **Your app is live at**: `https://YOUR-USERNAME.github.io/reach-tracker/`

6. **Install on your Galaxy S24**:
   - Open Chrome on your phone
   - Navigate to your GitHub Pages URL
   - Tap the **three-dot menu** (⋮) in Chrome
   - Tap **"Install app"** or **"Add to Home screen"**
   - The app icon will appear on your home screen!

### Updating the App

When you upload new files to GitHub:
- Your existing workout data is **safe** — it's stored in your browser's localStorage, separate from the app files
- Just replace the files in your repo and wait for Pages to rebuild
- Reload the app on your phone — the service worker will pick up the new version

### If "Install App" Doesn't Appear

1. Tap **⋮ → Settings → Site settings** in Chrome
2. Find your github.io site → **Clear & reset**
3. Revisit the URL — the install option should reappear
4. Alternatively, **⋮ → Add to Home screen** always works

### Option B: Local Testing

```bash
cd reach-tracker
python3 -m http.server 8000
```
Open `http://localhost:8000` in your browser.

---

## 📱 Using the App

### Logging a Workout
1. Tap any category card on the home screen, OR tap the **orange + button**
2. Select **one or more categories** — if you pick multiple, time splits evenly
3. Choose a duration, optionally add a name and notes
4. Hit **SAVE ACTIVITY** — earn XP!

### Calendar View
- Tap **Calendar** in the bottom nav
- Tap a day to see its activities
- Tap the highlighted date's **"+ Log Activity"** button to log for that specific date
- Use **Export to Calendar** to download an .ics file for Google Calendar

### Stats
- Tap **Stats** to see breakdowns by week/month/all-time
- Track upper vs. lower body balance and cardio vs. wellness focus

### Achievements & Levels
- Tap **Badges** to see your level, milestone track, and all 30 achievements
- Earn XP from every workout, with streak bonuses for consistency

---

## 📂 Files

| File | Purpose |
|------|---------|
| `index.html` | The complete app (HTML + CSS + JavaScript) |
| `manifest.json` | PWA configuration (icon, name, display mode) |
| `sw.js` | Service worker for offline caching |
| `icon-192.png` | App icon (192×192) |
| `icon-512.png` | App icon (512×512) |
