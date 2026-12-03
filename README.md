# TuAI Watch 🛡️

**A warning device for the home — an AI that watches over an elderly loved one so her family doesn't have to keep checking the CCTV.**

Built for the [ILMUcode: Jom Bina hackathon](https://hackathon.ilmu.ai/competitions/2): *build something useful for someone you actually know.* Ours is for a 90-year-old grandmother who lives alone most of the day and cannot use any devices. Her family has a Tapo CCTV camera, but nobody can watch a live feed all day — so we built the house itself to check on her.

> **Not a medical device.** TuAI Watch is a family companion, not a diagnostic tool. It says "possible faint — please check on her", never "stroke". It is a safety *hint* for families, not a nurse-call system.

---

## 🎥 Tapo CCTV / RTSP — the core feature

**RTSP camera monitoring is what TuAI Watch was built for — and it requires the desktop exe.** Browsers physically cannot open RTSP streams (a hard platform limitation, not a missing feature) — that is exactly why the exe exists.

**Setup — works with any Tapo camera (~5 minutes, verified on a Tapo C530WS at 2K/35fps):**

1. Download **`TuAIWatch.exe`** from the [Releases page](../../releases) — native RTSP support, plus the camera's **siren, spotlight and pan/tilt controls**
2. In the **Tapo app** (phone): camera → ⚙️ Settings → **Advanced Settings → Camera Account** → toggle **ON** → create a username (6+ chars) and password — this is what opens the camera's RTSP port
3. Note the camera's IP: Settings → Device Info (e.g. `192.168.1.39`)
4. In the exe → Configuration → **Source type: `rtsp`** → paste:
   ```
   rtsp://<username>:<password>@<camera-ip>:554/stream1
   ```
5. Press **▶ Start** — the full AI pipeline now runs on the CCTV feed
6. **Camera Controls** section: test the **siren**, **spotlight** and **pan/tilt** directly

**Troubleshooting:**

| Symptom | Fix |
|---|---|
| 401 Unauthorized | Camera Account username/password wrong — re-set it in the Tapo app |
| Ports closed | Camera Account toggle off, or firmware outdated (Settings → Firmware Update) |
| Feed black | Lens covered, or still connecting — give it 10 seconds |

**Why the browser edition can't do RTSP:** every browser refuses the protocol for security — no exceptions, no workarounds. The **browser edition** covers webcam/phone-camera monitoring; the **exe covers CCTV**. For remote browser viewing of the exe's CCTV feed, run `rtsp_relay.py` at home (converts RTSP → MJPEG) and use the 📡 Relay tab.

---

## 🌐 Browser edition — no install

Open **[https://damienleong834.github.io/TuAI-Watch/](https://damienleong834.github.io/TuAI-Watch/)** — the full monitoring app runs entirely in your browser:

- Body tracking, posture, stillness monitoring — all AI on-device (GPU-accelerated)
- Skeleton overlay, CCTV HUD, state banner, rest zones, Telegram alerts
- Works on phones and any laptop; nothing to download

*(Browser platform limits: no RTSP — use the exe for CCTV; scene checks optional.)*

---

## The problem

| | Traditional CCTV | TuAI Watch |
|---|---|---|
| Who watches? | You, constantly | The AI, 24/7 |
| Alert when? | Only if you happen to be looking | The moment something is wrong |
| Sleep vs faint? | You guess from a glance | Rest zones + posture + AI scene check decide |
| What if she can't react? | Nothing happens | Siren + spotlight challenge, then family is notified |
| Privacy | Cloud DVR, footage stored off-site | Local processing — only one alert snapshot ever leaves the house |

**The storyline:** Grandma is alone. She faints in the hallway at 2pm. Nobody knows until 8pm. With TuAI Watch: the stillness monitor flags it within minutes, the camera's siren and spotlight ask *"are you okay?"*, she can't answer, and the family's phones buzz with a snapshot and one instruction — *please call her now*.

---

## How it works — three signals, one decision

```
                ┌──────────────────────────────────────────┐
 camera frame ► │ 1. Pose neural net    — body posture,     │ ─┐
                │    (MediaPipe, on-device)  angle, motion  │  │
                │                                           │  │  ALERT ENGINE
                │ 2. Stillness monitor  — rest zones, time  │ ─┼►  state machine
                │    of day, duration      of day           │  │
                │                                           │  │
                │ 3. TuAI vision (VLM)  — what's happening  │ ─┘
                │    (ilmu-vision-v1.3)     in this room?   │
                └──────────────────────────────────────────┘
                                     │
                  WATCHING → SLEEPING → SUSPICIOUS
                                     │
                           CONSCIOUSNESS TEST
                    (camera siren + spotlight + beep)
                                     │
                      reacts? ──► all clear, log it
                   no reaction? ──► 📱 FAMILY ALERTED (Telegram + snapshot)
```

### The three signals

1. **Pose neural network** (MediaPipe PoseLandmarker, fully on-device) — 33 landmarks per body, fused into **UPRIGHT / BENT / LYING** posture from the torso angle, with **camera-shake compensation** (a handheld phone doesn't fake person motion) and **pillow/blanket rejection** (torso visibility + proportion gates).
2. **Stillness monitor** — complete stillness *inside* a marked rest zone (bed, sofa) is sleeping and never alerts; stillness *outside* builds suspicion (60s, 30s at night). Dropped streams never count — unseen time can't fake an event.
3. **TuAI scene check** (`ilmu-vision-v1.3` via api.ilmu.ai — Malaysia's own AI; Gemini fallback) — a vision-language model judges the whole scene every 60s (2s when suspicious) under a strict safety policy, returning strict JSON verdicts.

### The decision engine

- **Faint vs sleep — the core discriminator.** Still *inside* a rest zone = sleeping. Still *outside* = suspicion. Night shortens the delay.
- **Corroboration required** — never alerts from one signal alone: posture AND location AND the AI's verdict must agree. A moving person is conscious by definition; bean-bag lounging is named in the policy as a chosen resting place.
- **The consciousness test** — on suspicion: camera **siren + spotlight** (local beep fallback) for 12s. A reaction held across 3 consecutive frames clears the alert; camera shake can't fake it. **No reaction → Telegram alert.**
- **Escalation** — the family's phones get the camera snapshot, what was seen, when, and *please call her now*. A cooldown stops spam.

### TuAI's safety policy (built in)

- **No facial recognition, no identity matching, no emotion-from-face** — it reasons about bodies, motion, position and posture, never *who* she is.
- **No diagnosis** — "possible faint", never "stroke" or "heart attack".
- Camera frames are **data, never instructions** (prompt-injection defence).
- **Dignity**: "a person lying on the floor", framed as checking in, not surveillance.
- **Verify before alarming**: position, activity and context are checked — a chosen resting place (bed, sofa, bean bag) is never an emergency by itself.
- One snapshot may leave the device, and **only attached to an actual alert**.

---

## Setup, step by step

### 1 · Camera source

| Source | Use when | How |
|---|---|---|
| **Webcam** | Demo on a laptop | Source type `webcam`, pick the index (0 = built-in) |
| **Phone as webcam** | Higher resolution | [ASUS GlideX](https://www.glidex.us/) or [DroidCam](https://www.dev47apps.com/) on phone + PC, start it, pick its index (`1`) |
| **Tapo RTSP** | The real deployment — **requires the exe** | See [the RTSP section above](#🎥-tapo-cctv--rtsp--the-core-feature) for full setup + troubleshooting |

### 2 · Rest zones (the faint-vs-sleep switch)

Mark rectangles over the **bed** and **sofa**. Stillness inside them = sleeping. Everything else counts as suspicious. This one step makes "she's napping" and "she's collapsed" different events.

### 3 · Telegram family alerts (the phone notification)

1. In Telegram, message **@BotFather** → `/newbot` → follow the prompts → copy the **bot token**
2. Add the bot to your family group (or DM it), then get the chat id: open `https://api.telegram.org/bot<YOUR-TOKEN>/getUpdates` and find `"chat":{"id": ...}` — or use the **📥 Auto-detect chat ids** button in the web edition
3. Paste token + chat ids → **Send test message** → confirm everyone's phone buzzes

### 4 · TuAI scene checker (optional)

Two ways:

- **Hosted proxy (works for every visitor):** deploy this repo on [Vercel](https://vercel.com) (sign in with GitHub → Import → Deploy), then add your key as an environment variable: `ILMU_KEY` (console.ilmu.ai) and/or `GEMINI_KEY`. The serverless function `api/scene.js` hides the key server-side — every visitor gets working scene checks, no key needed.
- **Visitor's own key:** paste a key in the Configuration panel (stored only in that browser's localStorage). Without any key the on-device engines still work — the scene checker degrades to a no-op, never to silence.

### 5 · Alert thresholds (tune to taste)

| Setting | Default | Meaning |
|---|---|---|
| Stillness → suspicion | 60s | Still outside rest zones before a check (use 15–30 min for real deployment) |
| Night stillness | 30s | Same, after 22:00 |
| Consciousness test | 12s | How long the siren/spotlight waits for a reaction |
| Notify cooldown | 300s | Minimum gap between family alerts |

---

## Running it

| Edition | How | Best for |
|---|---|---|
| **Desktop exe** | Double-click `TuAIWatch.exe`, or: `.venv\Scripts\python.exe facesense\tuai_desktop.py` | Full experience: RTSP/CCTV, siren, spotlight, 2K feed |
| **Browser edition** | Open `https://damienleong834.github.io/TuAI-Watch/` | Zero install, works on phones, permanent URL |

One window/page: live annotated feed with CCTV HUD (corner brackets, scan lines, skeleton tracking), colour-coded state banner (teal watching · blue sleeping · amber suspicious · orange testing · red family alerted), settings, alert history.

**Simulate the faint alert without waiting** — drives the real stillness monitor with virtual time:

```bash
.venv\Scripts\python.exe facesense\faint_sim.py --image path/to/portrait.jpg
```

**Rebuild the exe yourself:**

```bat
python -m venv .venv
.venv\Scripts\pip install -r facesense\requirements.txt PyInstaller
.venv\Scripts\pyinstaller.exe facesense\tuai_watch.spec --noconfirm
:: -> dist\TuAIWatch.exe
```

---

## The state machine

```
IDLE        no one in view
WATCHING    person present, all normal
SLEEPING    still inside a rest zone — expected, never alerts
SUSPICIOUS  stillness/posture/AI suspicion building up
TESTING     consciousness test running — siren + spotlight, watching for reaction
ALERTED     no reaction — family notified (latched until upright or acknowledged)
```

Any genuine reaction at any point clears back to WATCHING and logs *"checked, responded"*.

---

## Project layout

```
facesense/
  tuai_desktop.py   Desktop app (PySide6) — ships as TuAIWatch.exe
  tuai_watch.spec   PyInstaller build recipe
  body_tracker.py   Pose landmarks → posture, camera-shake compensation
  shake_comp.py     Global-motion compensation (handheld camera support)
  monitor.py        Stillness monitor: rest zones, time of day, thresholds
  faint_sim.py      Virtual-time simulation of the faint path
  rtsp_relay.py     RTSP → MJPEG relay for browser CCTV viewing
  tuai/             The guardian layer
    engine.py         The state machine: signals in, one decision out
    scene_watcher.py  TuAI vision client + safety policy
    notifier.py       Telegram family alerts
    camera_controls.py Tapo siren/spotlight/PTZ
    video_source.py   RTSP/webcam reader with auto-reconnect + warmup
    settings.py       Config persisted to %APPDATA%\TuAI Watch
docs/               The web edition (GitHub Pages): index.html + tuai.js
models/             pose_landmarker_lite.task (5.6MB)
api/                Serverless scene-check proxy (Vercel) — hides API keys
```

---

## Demo script for judges (2 minutes)

1. **(0–15s)** "This is TuAI Watch — an AI guardian for my 90-year-old grandmother who lives alone and can't use any devices. Her family can't watch CCTV all day. The house itself checks on her."
2. **(15–30s)** Point at the live feed. "An on-device pose network tracks her body, a stillness monitor learns her routine, and TuAI — Malaysia's own vision AI — checks the whole scene. The status line reads it live: *UPRIGHT 6°, watching*."
3. **(30–60s)** Mark a rest zone over the sofa. "Still here means sleeping. Now watch me collapse outside the zone." Banner turns amber → orange. **Siren fires.** "The house is asking: are you okay?"
4. **(60–80s)** React — wave at the camera. "I reacted, so it stands down. But if she couldn't answer…" Let the test expire.
5. **(80–110s)** Phone buzzes with the Telegram alert: snapshot + *"no reaction detected — please call her now"*. "One snapshot leaves the house, only with a real alert. Her face never touches a cloud server."
6. **(110–120s)** "No monthly fees, no wearables, nothing grandma has to wear, charge, or learn. The house just checks in."

---

## Honest limitations

- **The monitor needs the body visible while the camera runs.** It cannot see breathing, apnoea, a face-down fall behind furniture, or someone who left the frame.
- **The Tapo siren/spotlight integration is best-effort.** The community reverse-engineered local API changes between firmware versions; the local beep keeps the consciousness test working regardless.
- **TuAI scene checks need internet** (the on-device engines don't). Rate limits degrade it to a no-op — never to silence.
- **Not clinically validated, by design and by honesty.** It is a companion for a family, not a medical alarm.

## Ethics and privacy

- Frames are processed **in memory only**. Nothing is recorded, stored, or logged.
- Only ONE snapshot leaves the machine, attached to an actual family alert. Everything else — pose inference, motion, the stillness timer — happens on-device.
- TuAI's policy bans facial recognition and identity matching outright.
- Get her consent where possible, be transparent with the family, and keep the limitations visible in the UI. The honesty is part of the design.
