# 🛠️ Self-Hosting the Cloudflare Worker Backend

NeuroFlow works out-of-the-box using the official cloud endpoint. However, if you are a developer who forked this repository and want to host your own **Groq AI Proxy**, **PIN-Protected Sync KV**, and **Creator Feedback Inbox** on your own Cloudflare account, follow this 5-minute guide.

---

## 🏗️ Architecture Overview

```text
[NeuroFlow App (Windows / Android)]
        │
        │  HTTPS POST (JSON)
        ▼
[Cloudflare Worker (Edge Proxy)]
   ├── Route 0: Feedback Inbox  ──► Cloudflare KV ("neuroflow_feedback_inbox")
   ├── Route 1: PIN Cloud Sync  ──► Cloudflare KV ("user_logs_<syncId>")
   └── Route 2: AI Mentor Proxy ──► Groq LPU API (openai/gpt-oss-120b)