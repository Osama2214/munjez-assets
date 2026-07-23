# Munjez Assets (Sounds)

This repository contains the official audio assets utilized by the **Munjez** productivity, task management, and focus application. The assets include high-quality focus soundscapes (white noise), notification sound effects, system alerts, and task completion tones.

---

## 📂 Repository Structure

All audio files are stored under the [sounds](file:///D:/munjez/munjez-assets/sounds) directory, categorized by function:

```
sounds/
├── complete/            # Task & goal completion sounds
├── notifications/       # App-wide notification sounds
├── reminders/           # Alarms and time-sensitive reminders
├── session-complete/   # Pomodoro & focus interval completion alerts
└── white-noise/         # Ambient loopable sounds for focus sessions
```

---

## 🎵 Sound Inventory

### 1. Task Completion (`sounds/complete/`)
Played when a user completes a task or milestone. Designed to provide positive acoustic reinforcement.
*   `notification-soft.mp3` — Gentle, low-frequency indicator.
*   `success-ding-soft.mp3` — Soft chime.
*   `success-pop.mp3` — Pop bubble-like indicator.
*   `success-premium.mp3` — High-fidelity success bell.
*   `ui-click-soft.mp3` — Basic tactile click.
*   `ui-tick.mp3` — Soft mechanical tick.

### 2. General Notifications (`sounds/notifications/`)
App-wide system notification audio alerts.
*   `notification-1.mp3` to `notification-4.mp3` — Standard multi-tone notification alerts.
*   `notification-alert.mp3` — Urgent alert chime.
*   `notification-bell-soft.mp3` — Minimalist bell ring.
*   `notification-ding-minimal.mp3` — Short, non-intrusive ding.
*   `notification-pop.mp3` — Micro pop sound.
*   `notification-soft.mp3` — Relaxing notification sound.

### 3. Task Reminders (`sounds/reminders/`)
Alerts designed to draw attention to scheduled notifications or overdue tasks.
*   `Clear Alert.mp3` — High-clarity alarm tone.
*   `Gentle Reminder.mp3` — Smooth, calming audio chime.
*   `Light Reminder.mp3` — Short acoustic notification.
*   `Quick Reminder.mp3` — Instant alert tone.
*   `Soft Alert.mp3` — Mild advisory warning alert.
*   `Strong Reminder.mp3` — Prominent, repetitive reminder alarm.

### 4. Focus Session Completion (`sounds/session-complete/`)
Alarms triggered when a Pomodoro, timebox, or custom focus session ends.
*   `session-complete-alert.mp3` — Classic alarm clock sound.
*   `session-complete-ding.mp3` — Bright completion chime.
*   `session-complete-modern.mp3` — Synth-styled sound effect.
*   `session-complete-pop.mp3` — Energetic completion chime.

### 5. Ambient White Noise (`sounds/white-noise/`)
Loopable environmental audio tracks played during focus sessions to mask distractions.
*   `beards.mp3` — Whispering/rustling ambient noise.
*   `boiling.mp3` — Steady boiling water sounds.
*   `cafe.mp3` — Low-level chatter and ambiance of a coffee shop.
*   `campfire.mp3` — Crackling campfire wood logs.
*   `chirp.mp3` — Countryside evening birds and crickets chirping.
*   `clock.mp3` — Regular metronome/ticking clock sound.
*   `deep-sea.mp3` — Hydrophone-style underwater deep sea acoustics.
*   `forest.mp3` — Gentle breeze, birds, and forest rustling.
*   `rain.mp3` — Heavy rainstorm backdrop.
*   `storm.mp3` — Thunderstorms and rolling rain.
*   `stream.mp3` — Fast-flowing mountain stream.
*   `wave.mp3` — Intermittent ocean waves crashing on the shore.

---

## ⚙️ Specifications & Optimization

*   **Format:** All files are encoded in standard **MP3** formats (`.mp3`) to ensure complete compatibility across web browsers (Chrome, Safari, Firefox, Edge) and native platforms (Desktop Electron/Neutralino, Mobile WebView).
*   **Compression:** Files are compressed to balance high acoustic fidelity with minimum file size to optimize page load performance.
*   **Looping:** Files under the `white-noise` category are edited to allow seamless looping without audible seams or harsh transitions.

---

## 🔗 Integration

Assets are typically hosted on a Content Delivery Network (CDN) or public storage bucket and fetched on-demand:
```
https://<cdn-domain>/sounds/white-noise/rain.mp3
```
Or imported locally in standard audio players:
```javascript
const audio = new Audio('sounds/complete/success-premium.mp3');
audio.play();
```

---

## 🔗 Useful Links

*   **Official Project Website:** [Munjez Website](https://munjez-website.vercel.app/)
*   **Developer Portfolio:** [Osama Portfolio](https://osama-portfolio-six.vercel.app/)

