# 🧠 The Science of Cognitive Interleaving

NeuroFlow is built around four evidence-based principles from cognitive psychology and neuroscience to maximize long-term retention during high-intensity study sessions.

---

## 1. Subject Interleaving (`A → B → C → A`)

Blocking (studying one subject for 4–5 hours straight) creates an *illusion of fluency*: because the same formulas stay warm in short-term memory, problems feel easier than they actually are during exams.

**Interleaving** forces your brain to unload one mental model and actively retrieve another (e.g., *Physics → Mathematics → Chemistry → Python / AI*). That retrieval effort strengthens neural pathways and improves your ability to recognize *which* strategy to apply on mixed exam papers.

### How NeuroFlow Implements It
- **Quick Subject Chips:** Switch between core subjects or add custom topics in one click.
- **Subject Balance Analytics:** Visually warns you if one subject is dominating your study hours so you keep your weekly rotation balanced.
- **AI Interleaving Planner:** The Groq Mentor reads your recent logs, strain scores, and breadcrumbs to generate your next 3 interleaved blocks automatically.

---

## 2. Auto-Regulated Ultradian Blocks (`45m` / `75m` / `90m`)

Human focus naturally oscillates in **ultradian rhythms** (~75–90 minutes of peak alertness followed by a dip in prefrontal cortex efficiency). Fixed 25-minute Pomodoro timers often interrupt deep problem-solving flow right as you hit peak concentration.

NeuroFlow adapts your next block and break length based on your actual logged strain:
- **Low Strain** (`Fatigue ≤ 2` and `Spills ≤ 1`) → Recommends a **90-minute** deep block.
- **Moderate Strain** (`Fatigue = 3`) → Recommends a **75-minute** standard block with a **15-minute** break.
- **High Strain** (`Fatigue ≥ 4` or `Spills ≥ 5`) → Scales down to a **45-minute** recovery block and a **25-minute** NSDR / active recovery break.

---

## 3. Working Memory Spill Tracking

Every time you switch to a distracting tab, check your phone, or lose your train of thought, you pay an **attention residue** penalty—taking minutes to rebuild your working-memory context.

- **Manual & Automated Tracking:** You can log distractions manually with the **Memory Spill** button, or enable **Strict Focus Shield (`v1.2.0` on Windows)** to track them automatically.
- **Why the 30-Second Grace Buffer Works:** Short, intentional lookups don't punish you, and whitelisted study sites/YouTube lectures keep the shield paused (`STUDY OK`). Crossing 30 seconds on an off-task window logs a spill and sounds a gentle chime—creating immediate metacognitive awareness before a 30-second glance turns into a 20-minute scroll.

---

## 4. The 5-Word Breadcrumb Protocol

The hardest part of interleaving is the startup friction when returning to a subject hours later. Leaving a **5-word breadcrumb** at the end of every block (e.g., *"Finished theory, start Examples XI.a"*) offloads the exact entry point from working memory into external storage.

When you return to that subject, NeuroFlow surfaces your last breadcrumb directly in your recent logs and passes it to the **Groq Mentor**, allowing one-click **Quiz Me** prompts tailored to the exact topic you left off on.