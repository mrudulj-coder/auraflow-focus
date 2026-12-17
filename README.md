# auraflow-focus
# AuraFlow
 
A small laptop app, switched on and off with an on-screen control, that lowers your music volume when someone calls your name, says "Excuse me", rings your house bell, or speaks loudly near you, then restores the volume afterwards.
 
> **Status:** Draft. Under development, no results published yet.
> **Not a safety system.** AuraFlow is a prototype. Do not rely on it to alert you to danger.
 
## Why
 
People who listen to loud music on earphones can miss someone calling or speaking to them. AuraFlow listens through the laptop microphone and ducks the music so you can notice.
 
## What it does
 
AuraFlow lowers the volume when it detects any of these:
 
| Trigger | How it is detected |
|---|---|
| Your name | Custom keyword model |
| "Excuse me" | Custom keyword model |
| House bell | Detector trained on your own recordings of your bell |
| Loud nearby speech (someone else, or you) | Voice activity detection plus an adaptive loudness threshold |
 
After 5 quiet seconds, the volume is restored to the level you had before ducking.
 
### How you use it
 
AuraFlow is a mode you switch on while working. You turn it on and off with an on-screen control. There are no keyboard shortcuts. The microphone is used only while AuraFlow is switched on. When you switch it off, it stops listening and releases the microphone. Whether that control lives in a small window or a system tray icon is still to be decided. A sensitivity slider, a calibration step and a crowd mode override are planned.
 
### Behaviour
 
- Name, "Excuse me" and bell detections lower the volume immediately.
- Loud speech lowers it only if it stays above the threshold for about 0.5 s.
- The threshold adapts to the room: background noise level plus a margin, with a minimum value.
- Ducking ramps down over about 300 ms to a configurable level (starting at 20%). It never raises a volume that is already lower.
- If you change the volume while it is ducked, your choice is kept.
- Crowd mode lowers the volume when the room stays noisy, using separate upper and lower limits to avoid bouncing.
- Your own loud speech will also lower the volume. Ignoring your own voice is not in v1.
 
While switched on, AuraFlow is in one of three states: `NORMAL`, `DUCKED` or `CROWD`. When switched off, it does nothing and the microphone is not in use.
 
## Privacy
 
- The microphone is used only while AuraFlow is switched on. When it is off, nothing is listened to.
- Audio is processed in memory only. Nothing is saved or sent anywhere.
- The microphone is not used while AuraFlow is switched off.
- Training recordings are kept in a private dataset and are never committed to this repository.
- Recordings of other people are made only with their consent.
 
## Not in v1
 
Mobile apps, typing detection, brown noise, smoke or phone alarm detection, siren classification, ignoring your own voice, speaker (non-earphone) playback, web demo.
 
## How it works
 
```text
Laptop mic (16 kHz mono)
   ├─► Name / "Excuse me" model ─► detected ──┐
   ├─► Bell detector ─────────────► detected ──┤
   └─► Silero VAD ─┬─ speech ──► level > threshold? ─┼─► State machine ─► Volume controller
                   └─ non-speech ─► noise floor ─────┘
```
 
Bell frames should not feed the noise floor estimate (design requirement, still to be verified).
 
## Tech stack
 
Python, `sounddevice`, `numpy`, Silero VAD, openWakeWord, `onnxruntime`.
 
Volume control by OS: `pycaw` (Windows), `osascript` (macOS), `pulsectl` (Linux). The operating system is still to be decided. The library for the on-screen control (window or tray icon) is also still to be chosen.
 
APIs and training steps are to be checked against current documentation before use.
 
## Repository structure
 
```text
auraflow/
├── README.md
├── PRD.md
├── requirements.txt
├── .gitignore            # excludes recordings and datasets
├── notebooks/            # Kaggle training and export
├── models/
├── src/
│   ├── audio_input.py
│   ├── name_detector.py
│   ├── speech_detector.py
│   ├── bell_detector.py
│   ├── noise_floor.py
│   ├── state_machine.py
│   └── volume_controller.py
├── tests/
├── eval/                 # scripts and summary results only
└── app.py
```
 
## Getting started
 
Not runnable yet. Planned usage once the first milestones pass:
 
```bash
pip install -r requirements.txt
python app.py
```
 
Thresholds and timings will live in one config file.
 
## Roadmap
 
1. Feasibility: name model separates your name from normal talk.
2. Volume control: lower and restore works on your OS.
3. Speech trigger: VAD, adaptive threshold and state machine pass unit tests.
4. Bell detector.
5. Integration: all triggers work live, with the on-screen on/off control.
6. Evaluation: results table and fixed vs adaptive threshold comparison.
7. Release: demo video and published limitations.
 
## Evaluation
 
Results will be published here once measured. Planned metrics:
 
| Metric | Target (proposed, not proven) |
|---|---|
| Name detection on unseen recordings | 90% or more |
| False name triggers | 1 per hour or fewer |
| Loud speech detection | 90% or more |
| Response time, end of name to volume lowered | 1 s or less |
| "Excuse me", bell, false speech triggers | To be set after measuring |
| CPU and RAM use | To be measured |
 
## Known limitations
 
- A single microphone cannot measure distance, so the second trigger is "loud speech", not "close speech".
- Crowded places may leave few non-speech frames for noise estimation.
- "Excuse me" is a common phrase and may cause more false triggers than a name.
- The bell detector is trained on one house bell and will not generalise to other sounds.
- The on-screen control may behave differently on Windows, macOS and Linux, especially if it is a tray icon. This is still to be checked against current documentation.

## Progress

- [ ] 1. Feasibility: name model separates your name from normal talk
- [ ] 2. Volume control: lower and restore works on the OS
- [ ] 3. Speech trigger: VAD, adaptive threshold and state machine pass unit tests
- [ ] 4. Bell detector
- [ ] 5. Integration: all triggers work live, with the on-screen on/off control
- [ ] 6. Evaluation: results table and threshold comparison
- [ ] 7. Release: demo video and limitations

### Log
- 2026-12-17: Wrote the README and settled the scope (name, "Excuse me", house bell, loud nearby speech).
 
## Licences
 
Datasets and pretrained models are subject to their own licences, which will be checked before publishing.
 
