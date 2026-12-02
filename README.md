# ◎ Lumen

**A study and focus coach for children and adults, right in the browser.**
Lumen helps you study with focus: it notices when attention drifts, suggests breaks at the right moment, takes
care of your eyes and posture, and turns study time into light for **Lumi**, a little firefly that grows with
every focused minute.

👉 **Try it:** [inesa07.github.io/Lumen](https://inesa07.github.io/Lumen/) · free, no installation

![Home](docs/screenshots/v6/home.png)

## What Lumen does

### 👋 Lumi says hello
On the first visit Lumi introduces itself in a few short steps and asks your age. Any age from 5 to 99 works,
so Lumen fits a 7-year-old, a teenager before exams and an adult who is learning something new.

<table><tr>
<td><img src="docs/screenshots/v6/welcome.png" alt="Lumi says hello"></td>
<td><img src="docs/screenshots/v6/age.png" alt="Choosing your age"></td>
</tr></table>

### 🎯 Focus lessons
You start a lesson, and Lumen follows attention through the webcam: eyes on the screen, the phone in hand,
tiredness (blinks, yawns) and mood. It suggests a break before attention drops. Lumi sits next to you and reads
its own book while you focus.

![Lesson](docs/screenshots/lesson.png)

### 🩺 Eyes and posture
- **Too close to the screen?** Lumen measures the distance with the camera and Lumi gently asks you to sit back.
- **Posture:** Lumen notices slouching, leaning in and a tilted head.
- **Eye exercise** during breaks, with a short explanation of why it helps the eyes.
- The camera got more accurate: it follows slow movement, ignores false blinks when the head is turned and
  works in a dark room.

<table><tr>
<td><img src="docs/screenshots/v6/too-close.png" alt="Too close to the screen"></td>
<td><img src="docs/screenshots/v6/eye-exercise.png" alt="Eye exercise"></td>
</tr></table>

### 📚 Lessons that fit you
- **Lesson length by age:** short lessons for young children, longer ones for teenagers and adults.
- **Short steps:** a big task can be split into small steps that are easier to start.
- **Smart breaks** at the right moment, not only by the clock.
- **Weekends, holidays and exam week:** weekends have a lighter goal, on holidays the streak and Lumi rest,
  and in exam week the daily goal is a little bigger.

![Study settings](docs/screenshots/v6/study-settings.png)

### 🪲 Lumi, the study friend
- Every focused minute gives Lumi **light 🔆**. With enough light Lumi grows (6 stages) and unlocks outfits.
- Lumi lives in a little world you choose: a lake, a forest, a garden, the ocean, the sky or space,
  with day and night, seasons, weather and holidays.
- Lumi misses you after a few days without lessons, falls asleep after three, and is happy when you come back.

<table><tr>
<td><img src="docs/screenshots/lumi.png" alt="Lumi"></td>
<td><img src="docs/screenshots/asleep.png" alt="Lumi fell asleep"></td>
</tr></table>

### ⭐ My dream
A child talks with their parents and writes a dream (for example, "a trip to the zoo").
Lumen counts how many stars it needs, fairly for how this child usually studies. Stars come from focused
lessons, and Lumi changes on the way to the dream: at 25 %, 50 % and 75 %, and a celebration at the end.

![My dream](docs/screenshots/dream.png)

### 💛 Motivation without pressure
- **Personal records:** your longest focus, the most focused minutes in one lesson, the longest time without the phone.
- **Kind words from Lumi** after a hard lesson, and praise for good habits.
- **"How was the lesson?"** with one tap: 😊 😐 😕
- **Day streak with freezes:** a missed day uses a 🧊 freeze automatically, so one bad day doesn't take
  everything away.

### 🧭 An AI tutor that helps to think
The AI tutor doesn't give ready answers to homework. It asks guiding questions and gives one small hint at a
time, so you solve the task yourself. It can draw a simple picture to explain an idea, help plan an essay
without writing it, remembers topics that were hard and suggests a short warm-up. You can ask with your voice.
It is made safe for children: it stays kind and tells a parent when a child needs help.

![AI tutor](docs/screenshots/ai-tutor.png)

### 👪 For parents
A parent mode protected by a PIN: progress, a **short weekly report with one tip**, the dream, and control over
the AI tutor (for example, hints only).

![Parent report](docs/screenshots/v6/report.png)

### ♿ Comfortable for everyone
- **Quiet mode** without sounds and pop-ups, **bigger text** and an **easy-to-read font** for dyslexia.
- **Lumi speaks** the welcome and short messages aloud.
- Works on a **computer, a tablet and an iPad**, and on a phone.
- **Works offline** and starts fast.
- English, Russian and Armenian.

<table><tr>
<td><img src="docs/screenshots/v6/comfort.png" alt="Comfort settings"></td>
<td><img src="docs/screenshots/v6/armenian.png" alt="Lumen in Armenian"></td>
</tr></table>

### 🖥️ Lumi on the desktop
A Mac desktop widget with Lumi's world, real weather and seasons, the dream and today's goal.
Lumi is happy after a lesson, misses you, or falls asleep when you haven't studied for a few days.
"Lumen mini" is a small window you can add to the Dock.

<table><tr>
<td><img src="docs/screenshots/widget/forest-happy.png" alt="Widget: forest"></td>
<td><img src="docs/screenshots/widget/lake-missing.png" alt="Widget: Lumi misses you"></td>
<td><img src="docs/screenshots/widget/sky-asleep-snow.png" alt="Widget: Lumi asleep in winter"></td>
<td><img src="docs/screenshots/widget/ocean-ready.png" alt="Widget: the dream is ready"></td>
</tr></table>

## 🔒 Privacy first

The camera is processed **on your own computer**, inside the browser. Video and photos are never uploaded or
saved. Only numbers like "45 minutes, 82 % focus" are kept. Lessons are stored in the browser, or in your
account when you sign in.

## How it works

| Part | Technology |
|---|---|
| Face, eyes, head direction, expressions | MediaPipe Face Landmarker (WebAssembly, on the device) |
| Distance to the screen | the size of the iris in the picture (it is about 11.7 mm in everyone) |
| Phone detection | EfficientDet-Lite object detection |
| Attention, tiredness, posture, mood, breaks | a tracker that compares the signals with your own calm baseline |
| App | plain JavaScript modules, no build step |
| Offline and fast start | a service worker that keeps the app and the models on the device |
| Data | IndexedDB in the browser, offline-first sync with Supabase (PostgreSQL with Row Level Security) |
| AI tutor | Gemini through a Supabase Edge Function (the key stays on the server) |
| Hosting | GitHub Pages |

## Run it locally

No build step and no `npm install` needed.

```bash
python3 -m http.server 5173
# open http://localhost:5173/
```

The camera works on `https://` or `http://localhost`.
Add `?fake=1` to the address to try it with a simulated student instead of a camera.

Tests: `node --test`

## Project structure

```
index.html            the app
sw.js                 offline mode and fast start
src/vision/           camera and MediaPipe, plus a simulated student
src/core/             the tracker, statistics, Lumi, the dream, lesson plans and the AI tutor
src/data/             browser storage and cloud sync
src/server/           the app's API, running inside the browser tab
static/               pages, styles and Lumi's drawings
desktop-widget/       the Mac widget (Übersicht)
supabase/             database schema and server functions
tests/                unit tests
docs/                 notes on accounts, the AI tutor and the roadmap
```

## What's next

- **"Report a problem or an idea"** button right inside the app, so families can tell me what to improve.
- **A simpler first visit:** a shorter welcome, the first lesson in one tap, a simple lesson screen for
  beginners and tips at the moment they are needed.
- **Automatic tests and error reports,** so new updates don't break what already works.

---

Made by **Inesa Sargsyan** · [inesa07.github.io/Lumen](https://inesa07.github.io/Lumen/)
