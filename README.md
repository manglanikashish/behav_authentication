# behav_authentication

## 🧠 What is Behavioral Authentication?

Traditional authentication relies on **what you know** (password) or **what you have** (OTP). Behavioral authentication adds a third layer — **how you behave**.

BehaviorAuth silently collects your behavioral patterns during login:

| Signal | What It Captures |
|---|---|
| ⌨️ **Keystroke Dynamics** | How long you hold each key (dwell time) and the gap between keystrokes (flight time) |
| 🖱️ **Mouse Movements** | Speed, direction, and velocity of your cursor movements and clicks |
| 🕐 **Login Time** | Hour of the day you log in and how long you take to complete the form |

On your **first login**, these patterns are stored as your behavioral fingerprint.  
On your **second login**, your live behavior is compared to the stored profile using a weighted similarity algorithm.  
If the match score is **60% or above** → ✅ Access Granted. Below 60% → ❌ Access Denied.

---

## ✨ Features

- 🔬 **Behavioral Biometrics** — Keystroke dynamics, mouse tracking, and session timing
- 📐 **Weighted Similarity Engine** — 8-feature algorithm with configurable weights
- 🎨 **Glassmorphism UI** — Vibrant animated gradient design with floating background blobs
- ✅ **Live Username Validation** — Only letters and numbers allowed; invalid characters blocked in real time
- 💾 **localStorage Persistence** — Profiles saved client-side across sessions
- 📊 **Live Metrics Display** — Real-time keystroke count, mouse event count, and session timer
- 🎯 **Animated Score Bar** — Visual similarity score shown after each login attempt
- 📱 **Responsive Design** — Works on desktop and mobile
- ⚡ **Zero Dependencies** — Pure HTML, CSS, and JavaScript. No npm, no build tools.

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                        USER LOGS IN                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
              ┌───────────▼───────────┐
              │  Profile stored?      │
              └───────────┬───────────┘
                          │
           ┌──────────────┴──────────────┐
           │ NO                          │ YES
           ▼                             ▼
  ┌─────────────────┐         ┌─────────────────────┐
  │  Enroll User    │         │  Compare Behavior   │
  │  Store profile  │         │  with stored data   │
  └─────────────────┘         └──────────┬──────────┘
                                         │
                          ┌──────────────┴─────────────┐
                          │ Score ≥ 60%?                │
                          └──────────────┬──────────────┘
                                         │
                           ┌─────────────┴─────────────┐
                           │ YES              │ NO      │
                           ▼                  ▼         │
                    ✅ ACCESS          ❌ ACCESS        │
                      GRANTED            DENIED         │
```

### Similarity Algorithm

The system computes a **weighted Euclidean similarity score** across 8 behavioral features:

| Feature | Weight | Description |
|---|---|---|
| `avgDwell` | 25% | Average key hold duration (ms) |
| `avgFlight` | 20% | Average time between keystrokes (ms) |
| `avgVX` | 15% | Average horizontal mouse velocity |
| `keystrokeCount` | 10% | Total number of key presses |
| `avgVY` | 10% | Average vertical mouse velocity |
| `mouseCount` | 8% | Total mouse movement events |
| `loginHour` | 7% | Hour of the day (0–23) |
| `sessionMs` | 5% | Total time spent before submitting |

## 📁 Project Structure

```
behavior-auth/
│
├── index.html          # Main HTML — login form + result screen
├── style.css           # All styles — glassmorphism, animations, validation UI
├── auth.js             # Authentication engine — tracking + similarity + logic
└── README.md           # This file
```

### File Responsibilities

**`index.html`**
- Two-screen layout: login screen and result screen
- Username field with live validation hooks (`oninput="validateUsername()"`)
- Live metric chips showing keystroke count, mouse events, session time

**`style.css`**
- CSS variables for the full color palette (`--teal`, `--coral`, `--violet`, etc.)
- Animated floating background blobs using `@keyframes`
- Glassmorphism card with `backdrop-filter: blur()`
- Gradient CTA button with continuous `background-position` animation
- Validation states: `.input-ok` / `.input-err` with color-coded borders and hints

**`auth.js`**
- `validateUsername()` — live input sanitization and feedback
- `attachKeyListeners()` — captures dwell time and flight time per keystroke
- `attachMouseListeners()` — captures X/Y velocity vectors per mouse event
- `buildProfile()` — aggregates raw events into a compact numeric profile
- `similarity(p1, p2)` — weighted similarity computation
- `handleLogin()` — enroll on first login, verify on subsequent logins
- `showResult()` — renders the result screen with score bar animation

---

## 🎨 Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Page structure, semantic elements |
| **CSS3** | Glassmorphism, keyframe animations, CSS variables, grid/flexbox |
| **Vanilla JavaScript** | All logic — tracking, profiling, similarity, DOM manipulation |
| **localStorage** | Client-side behavioral profile persistence |
| **Google Fonts** | Outfit (display) + JetBrains Mono (metrics/code) |

---

## ⚙️ Configuration

You can tweak these constants at the top of `auth.js`:

```javascript
const STORAGE_KEY = 'behaviorAuth_v3';  // localStorage key name
const THRESHOLD   = 0.60;               // similarity threshold (0.0 – 1.0)
                                        // 0.60 = 60% match required
```

To make the system **stricter**, raise the threshold (e.g. `0.90`).  
To make it **more lenient**, lower it (e.g. `0.45`).

You can also adjust individual **feature weights** in the `similarity()` function inside `auth.js` to prioritise different signals.

---

## ✅ Username Validation Rules

The username field enforces strict rules in real time:

| Rule | Detail |
|---|---|
| ✅ Allowed characters | Letters `a–z`, `A–Z` and digits `0–9` only |
| ❌ Blocked characters | Spaces, symbols (`@`, `!`, `#`, `_`, `-`, etc.) — stripped instantly |
| 📏 Minimum length | 3 characters |
| 📏 Maximum length | 20 characters |
| 🎨 Live feedback | Green border + `✓` when valid · Red border + `✕` when invalid |

---

## ⚠️ Limitations

This project is a **proof-of-concept / academic demo**. It is not intended for production use.

- Passwords are stored in **plain text** in `localStorage` — no hashing
- All data is **client-side only** — can be cleared by the user via browser DevTools
- A single enrollment session may not be representative of long-term behavior
- The 60% threshold may need tuning based on individual typing speed

---

## 🔭 Future Scope

- [ ] Server-side profile storage with encrypted behavioral data
- [ ] Password hashing with bcrypt / Argon2
- [ ] Multi-session profile averaging for improved accuracy
- [ ] Machine learning model (SVM / neural network) for classification
- [ ] Touch gesture and swipe pattern tracking for mobile
- [ ] Continuous authentication (monitor behavior during the entire session)
- [ ] Admin dashboard to view enrolled profiles and similarity scores
      
Project Author: Kashish Manglani
