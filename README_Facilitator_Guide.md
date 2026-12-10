# Digital Twin Workshop: Facilitator Guide

## What's in the pack
| File | What it is |
|---|---|
| `notebooks/labN_..._trackA.ipynb` | **Run & Tweak**: all the code is written; attendees change 👈 TWEAK values |
| `notebooks/labN_..._trackB.ipynb` | **Build It**: key functions are left as ✍️ TODOs, with 🧪 self-check cells |
| `Digital_Twin_Lab_Handouts.pdf` | Printable student handouts: steps, discussion questions, extensions, rubric (one page per lab) |

All 5 labs share one running example, the **Smart Classroom** (temperature, CO₂, students, AC). Every notebook is self-contained, so any lab can be opened on its own.

| Lab | Concept | Wow moment |
|---|---|---|
| 1. Build the Twin | State sync, update rate vs cost | The twin turns into a staircase as updates get rarer |
| 2. Break the Sensor | Model + data > either alone | The predict-and-correct twin halves the error of plain smoothing |
| 3. What-If | Simulation and calibration | The badly calibrated twin says the exam room is safe for 39 min; really it's 18 |
| 4. Predict the Failure | Anomaly detection, alert rules, RUL, LSTM | About 7 days of warning before the fan fails; the LSTM can't foresee the failure |
| 5. Close the Loop | MQTT pub/sub, two-way control | Two laptops: the twin switches the room's AC by itself |

## Before the workshop
1. **Host the notebooks.** Put them in a public GitHub repo (each one then opens with `https://colab.research.google.com/github/<user>/<repo>/blob/main/notebooks/<file>.ipynb`) or in a shared Google Drive folder.
2. **Make one QR code** that points to the folder or repo, and put it on your first and last slides.
3. **Tell attendees to come signed in to Google**, because Colab needs a login.
4. **Test MQTT from the venue Wi-Fi** (Lab 5, `MODE = "broker"`, two browser tabs, same `PAIR_CODE`). If port 1883 is blocked, set `USE_WEBSOCKETS = True` with `PORT = 8000` (HiveMQ) or `8080` (Mosquitto). If nothing gets through, run Lab 5 in `offline` mode. It works without internet.
5. Open every Track A notebook once and **Run all**, so you have saved outputs to show if the Wi-Fi dies.

## On stage: picking a track (at about 0:45)
Ask: *"Hands up if you'd enjoy writing some Python today."*
- **More than half, and the Wi-Fi is good** → Track B. Anyone who prefers can open Track A instead, since it's the same lab.
- **Few, or the laptops are mixed** → Track A. Live-code one Track B TODO yourself on the projector.
- **No Wi-Fi** → demo from your laptop using the saved outputs.

Short on time? Run Labs 1, 3 and 5. They tell the full story (shadow → what-if → twin). Labs 2 and 4 make good take-home assignments.

## Tips
- Each lab takes about 15 minutes in Track A and 20–25 minutes in Track B.
- Track B learners who get stuck can open the matching Track A notebook, which has the completed solution.
- Self-check cells print ✅ / ❌ / ⏳ with hints, so professors can reuse them as auto-graders.
- Each notebook ends with discussion questions, extensions, a 10-point rubric and the CS courses the lab fits into.
- Lab 4 Step 6 (LSTM) uses TensorFlow, which Colab already has. It takes about 30 seconds.
- Lab 5 on public brokers: every pair must use a **unique PAIR_CODE**, and nobody should send personal data.
