# TuAI Watch 🛡️

**A warning device for the home — an AI that watches over an elderly loved one so her family doesn't have to keep checking the CCTV.**

Built for the [ILMUcode: Jom Bina hackathon](https://hackathon.ilmu.ai/competitions/2): *build something useful for someone you actually know.* Ours is for a 90-year-old grandmother who lives alone most of the day and cannot use any devices. Her family has a CCTV camera, but nobody can watch a live feed all day — so we built the house itself to check on her.

> **Not a medical device.** TuAI Watch is a family companion, not a diagnostic tool. It says "possible faint — please check on her", never "stroke". It is a safety *hint* for families, not a nurse-call system.

**Live: https://tuaiwatch.vercel.app** — open it, allow the camera, press ▶ Start watching. Nothing to install.

---

## What it does

```
IDLE        no one in view
WATCHING    person present, all normal
SLEEPING    lying down, cleared by the AI scene check as rest
SUSPICIOUS  stillness/posture suspicion building up
TESTING     consciousness test — an alarm sounds, TuAI watches for a reaction
ALERTED     no reaction — family notified on Telegram (latched until upright or acknowledged)
```

Any genuine reaction at any point clears back to WATCHING and logs *"checked, responded — all clear"*.

### The three layers that decide

1. **On-device skeleton AI** (MediaPipe Pose, in-browser): tracks up to 4 people per camera — posture (UPRIGHT / BENT / LYING), torso angle, motion, stillness duration. Nothing is uploaded.
2. **Consciousness test**: when something looks wrong, TuAI first *asks* — an alarm sounds for a configurable window while it watches for movement. A response clears the alert; silence escalates it. This is what stops "she's napping" from becoming a false alarm.
3. **ILMU Vision scene check**: a frame is sent to the ILMU vision model (server-side, key hidden) which judges the scene — resting on a chosen resting place is never an emergency; collapsed on the floor is. Its verdict can veto a posture trigger or confirm an emergency.

### Camera sources

| Source | How |
|---|---|
| **Webcam** | Pick it from the source dropdown — works instantly |
| **Phone camera** | Phone mode prefers the back camera; 🔄 flips front/back |
| **CCTV / RTSP** | Browsers cannot open RTSP, so run a small relay at home (`rtsp_relay.py` — RTSP → MJPEG, see the competition repo) and paste its URL. Direct MJPEG streams (e.g. the IP Webcam app: `http://<phone-ip>:8080/video`) also work |
| **Anything MJPEG** | Any URL ending in a stream path — the app auto-probes `/video` and `/stream` |

### Telegram family alerts

1. In Telegram, message **@BotFather** → `/newbot` → copy the **bot token**
2. Message the bot once (press Start), then use the **📥 Auto-detect chat ids** button — or open `https://api.telegram.org/bot<YOUR-TOKEN>/getUpdates` and find `"chat":{"id": ...}`
3. Paste token + chat ids → **🧪 Send test message** → confirm everyone's phone buzzes

On escalation the family gets a **snapshot + plain-language alert** ("Body horizontal for 22s — no reaction to the check"). If the photo can't be sent, the text alert still goes out.

### Alert thresholds

| Setting | Default | Meaning |
|---|---|---|
| Stillness → suspicion | 60s | Motionless before a check (use 15–30 min for real deployment) |
| Night stillness | 10s | Same, after 22:00 — tighter at night |
| Consciousness test | 12s | How long the alarm waits for a reaction |
| Scene check interval | 60s | ILMU Vision cadence when idle; auto-tightens to 8s when lying or testing |
| Notify cooldown | 300s | Minimum gap between family alerts |

---

## Privacy

- Pose detection and all monitoring run **on-device in the browser**. Video frames never leave the house.
- The only thing that leaves is **one alert snapshot**, sent to your own family Telegram chat — and only when a real alert fires.
- The AI scene checker sees a single downscaled frame per check; the ILMU key lives in the Vercel serverless function, never in the browser.
- TuAI's safety policy bans facial recognition and identity matching outright; frames are data, never instructions.
- Nothing is recorded, stored, or logged. Config lives in your browser's localStorage.

---

## Project layout

```
docs/               The web edition source: index.html + tuai.js
api/
  index.py          Vercel Python entrypoint — serves the site AND the /api/scene
                    proxy (ILMU Vision, fallback Gemini; keys in env vars)
  web_*             Bundled copy of docs/ served by the function
  requirements.txt  requests only
vercel.json         /api/scene rewrite
requirements.txt    Root (Vercel build)
```

Deploy: import the repo on Vercel, set `ILMU_KEY` (and optionally `GEMINI_KEY`) as environment variables, deploy. Static hosting alone (e.g. GitHub Pages from `docs/`) also works — scene checks simply degrade gracefully without the proxy.

---

## Honest limitations

- **The monitor needs the body visible.** It cannot see breathing, apnoea, a face-down fall behind furniture, or someone who left the frame.
- **Scene checks need internet** (the on-device engines don't). Rate limits degrade them to a no-op — never to silence.
- **Not clinically validated, by design and by honesty.** It is a companion for a family, not a medical alarm.

## Ethics

- Get her consent where possible, be transparent with the family, and keep the limitations visible in the UI. The honesty is part of the design.
