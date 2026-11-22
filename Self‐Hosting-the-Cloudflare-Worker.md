# 🛠️ Self-Hosting the Cloudflare Worker Backend

NeuroFlow uses a lightweight **Cloudflare Worker** to handle three things without exposing API keys in the client app:
1. **Groq AI Mentor Proxy** (forwards study-coach prompts to Groq LPU inference).
2. **PIN-Protected Cloud Sync** (merges and stores study logs in Cloudflare Workers KV).
3. **In-App Feedback & Creator Inbox** (stores user feedback and protects reads behind a Creator PIN).

---

## 🏗️ Architecture Overview

```text
NeuroFlow Client (Windows / Android)
        │
        ├── action: "sync"            ──► Validates (syncId + syncPin) ──► Merges logs in KV
        ├── action: "submit_feedback" ──► Appends feedback entry       ──► Stores in KV
        ├── action: "get_feedback"    ──► Validates (adminPin)         ──► Returns inbox list
        └── prompt (default)          ──► Proxies request              ──► Groq Chat Completions API
```

---

## ⚙️ Prerequisites

- A free [Cloudflare](https://dash.cloudflare.com/) account with **Workers & Pages** enabled.
- A **Cloudflare KV Namespace** (e.g., `NEUROFLOW_KV`) bound to your Worker.
- A free [Groq](https://console.groq.com/) API key.

---

## 🔑 Required Worker Secrets & Bindings

In your Cloudflare Worker **Settings → Variables and Secrets**, configure:

| Name | Type | Purpose |
| :--- | :--- | :--- |
| `NEUROFLOW_KV` | KV Namespace Binding | Persists PIN-locked user study logs and feedback messages. |
| `GROQ_API_KEY` | Secret | Used by the Worker to call `https://api.groq.com/openai/v1/chat/completions`. |
| `CREATOR_PIN` | Secret | Unlocks the `get_feedback` Creator Inbox tab inside NeuroFlow. |

---

## 🔗 Connecting Your NeuroFlow Build

1. Deploy your Worker and copy its `*.workers.dev` URL.
2. Open `lib/providers.dart` in the NeuroFlow repository and update `kSelfHostedApiUrl`:
   ```dart
   const String kSelfHostedApiUrl =
       '[https://your-worker-name.your-subdomain.workers.dev/](https://your-worker-name.your-subdomain.workers.dev/)';
   ```
3. *(Optional)* To pass a fallback Groq key at build time without committing it to Git, use `--dart-define`:
   ```bash
   flutter build windows --release --dart-define=GROQ_API_KEY=gsk_your_key_here
   ```