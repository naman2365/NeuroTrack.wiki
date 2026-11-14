# 🧠 The Science of Cognitive Interleaving

Most study timers are built around the 1980s **Pomodoro Technique** (25 minutes of work, 5 minutes of rest, repeated on the same subject for hours). While useful for basic tasks, cognitive psychology research shows that marathon single-subject "blocking" creates an illusion of competence while leading to rapid mental fatigue and poor long-term retention.

**NeuroFlow** replaces passive time-tracking with four active cognitive mechanisms:

---

## 1. Subject Interleaving (`A → B → C → A`)

| Study Method | Pattern | Cognitive Effect |
| :--- | :--- | :--- |
| **Traditional Blocking** | `Physics → Physics → Physics → Physics` | Brain enters autopilot; short-term working memory mimics deep understanding, but recall drops sharply after 48 hours. |
| **NeuroFlow Interleaving** | `Physics → Mathematics → Chemistry → Physics` | Forces the brain to continuously **flush and reload** distinct mental schemas, strengthening neural retrieval pathways. |

### How NeuroFlow Implements It
* Your enrolled subjects live as quick-switch chips at the top of the workstation.
* The **Groq AI Planner** analyzes your recent blocks to prescribe a 3-subject rotation so no single subject dominates your day (tracked live via the **Subject Balance** bars).

---

## 2. Auto-Regulated Ultradian Blocks (`45m` / `75m` / `90m`)

Human deep focus operates in **Ultradian Rhythms** (roughly 60 to 90 minutes) rather than rigid 25-minute slices. Cutting off a complex Physics derivation or coding problem at minute 25 destroys flow state.

Instead of a fixed timer, NeuroFlow dynamically calculates your next block length using your most recent **Fatigue Score (1–5)** and **Memory Spills**:

* **High Energy (`Fatigue ≤ 2` and `Spills ≤ 1`):** Scales your next block up to **90 minutes** for deep problem-solving.
* **Baseline Flow (`Fatigue = 3`):** Recommends the standard **75-minute** block.
* **High Cognitive Strain (`Fatigue ≥ 4` or `Spills ≥ 5`):** Automatically downshifts your next block to **45 minutes** and triggers an extended **25-minute NSDR (Non-Sleep Deep Rest)** recovery break.

---

## 3. Working Memory Spill Tracking

Whenever you are mid-derivation and suddenly check your phone, open a random browser tab, or lose your train of thought, your working memory experiences an **attention spill**. 

* Tapping the **`Memory Spill / Distraction`** button during a block logs the exact count of context switches.
* High spill counts act as an early warning signal of prefrontal cortex fatigue—even before you consciously feel tired.

---

## 4. The 5-Word Breadcrumb Protocol

The hardest part of switching subjects is **startup friction**—wasting the first 15 minutes of a study session figuring out where you left off yesterday.

At the end of every NeuroFlow session, you write a **5-Word Breadcrumb** (e.g., *"Completed Q14, start integration by parts"*).
* When you return to that subject later, your breadcrumb is waiting in your log history.
* Tapping **`Resume My Breadcrumb`** or **`Quiz Me`** inside the Groq Mentor instantly generates a custom 3-bullet refresher or recall question based on that exact note!