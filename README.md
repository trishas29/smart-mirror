# AI Gym Mirror

An AI squat coach that runs in your phone's browser. Prop your phone up beside you, and it watches you squat from the side, measures your knee angle, counts your reps, tells you out loud when a squat isn't deep enough, and suggests when to go heavier or lighter.

- **Try it:** https://smart-mirror-nu.vercel.app
- **Article:** https://medium.com/@trishas2902/i-built-an-ai-gym-mirror-that-coaches-like-a-trainer-67317d23aae8
- **Demo video:** https://youtu.be/XtAeFEQsGN8

No app to install, no account, and no video ever leaves your phone.

## Results

Tested on 100 squats (10 sets of 10, filmed and counted by hand, 1 person):

| Measure | Result | Goal |
| --- | --- | --- |
| Squats judged correctly (deep enough or not) | 98 of 100 (98%) | 95% |
| Deliberate half squats caught | 19 of 19 (100%) | 85% |
| Full squats wrongly called shallow | 2 of 81 (2.5%) | — |
| Normal speed / fast | 96% / 100% | — |

It never missed a squat. It counted one extra rep when I bent down to tap "New set".

## How to use it

1. Open https://smart-mirror-nu.vercel.app on your phone (Safari or Chrome).
2. Type any extra weight you're lifting (0 = bodyweight).
3. Prop the phone at hip height, 2–3 metres away, pointing at your **side**, with your whole body and feet in frame.
4. Tap **Start camera**, turn the silent switch off, and squat.

## How it works

About 15–20 times a second, the mirror:

1. Finds 33 body points with Google's MediaPipe Pose Landmarker.
2. Picks the leg it can see best (highlighted in yellow).
3. Checks you're side-on by comparing shoulder width with torso length. More than 20° off side-on → "Turn sideways" and counting pauses.
4. Measures the knee angle (hip → knee → ankle), averaged over the last 3 readings.
5. Counts a rep when the knee bends past 120° and comes back up past 150°.
6. Judges depth: below 80° → good rep (high beep + rep number spoken). Otherwise → "Lower" and the rep isn't counted.
7. Skips frames where the hip, knee or ankle isn't clearly visible, and says "Step back" if the legs are lost for about a second.

**Weight advice:** 10 clean reps in a row → suggests going heavier (or adding weight, if bodyweight). 3 shallow reps in a row → suggests going lighter (or focusing on depth, if bodyweight). Buttons: +2.5 lb, −2.5 lb, Custom, OK.

## Settings

All in `web/index.html`, near the top of the script:

| Setting | Value | What it does |
| --- | --- | --- |
| `DOWN` | 120° | Knee angle that starts a rep |
| `UP` | 150° | Knee angle that ends a rep |
| `DEEP_ENOUGH` | 80° | A rep counts only if the knee goes below this |
| `SIDE_ON_LIMIT` | 20° | Pauses counting if you're turned further than this |
| `CLEAN_STREAK` | 10 | Good reps in a row before "go heavier" |
| `SHALLOW_STREAK` | 3 | Shallow reps in a row before "go lighter" |

Link options: add `?model=full` to use MediaPipe's larger model, or `?cpu=1` to force the processor instead of the graphics chip.

## Built with

- JavaScript, in a single file: `web/index.html`
- MediaPipe Tasks Vision **0.10.14**, Pose Landmarker (lite model by default)
- Hosted on Vercel (Root Directory: `web`)

## Run it yourself

1. Clone the repo.
2. Serve the `web` folder, for example: `npx serve web`
3. Open the address it prints in a desktop browser (the camera works on `localhost`).

To use it on a phone, it must be served over HTTPS. The easiest way is to deploy to Vercel with Root Directory set to `web`.

## Testing it yourself

1. Tap **New set** before each set, and do 10 squats. Plan which ones will be half squats on purpose.
2. Film the set, or screen-record it.
3. Tap **Save log** to download a CSV with one row per rep: `set, attempt, extra_weight_lb, counted, lowest_knee_deg, lowest_hip_gap, cue, advice, time`.
4. Compare the log with your plan and the video, rep by rep.

## Limitations

- Checks squat depth only, not back rounding, heel lift or knees caving in.
- One camera from the side: movement toward or away from the camera is invisible.
- Thresholds were tuned on one person.
- The side-on check assumes an average shoulder width.

## Credits

- Based on the idea of LearnOpenCV's [AI Fitness Trainer using MediaPipe: Squats Analysis](https://learnopencv.com/ai-fitness-trainer-using-mediapipe), rebuilt for the web.
- Side-view guidance from Dr. Rodrigo Bini (La Trobe University).
- Pose detection by [Google MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker).

Built by Trisha Singh
