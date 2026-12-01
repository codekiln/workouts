# Workouts

A weekly training plan built from Andrew Huberman's *Protocols* (2026), Chapter 2, with a set-by-set log, a quiz on how the plan works, and a prompt for coaching by voice with an AI assistant.

Site: https://codekiln.github.io/workouts/

## Using it

- Open the site on your phone. The **Session** tab shows the day's workout. Saturday is Day 1.
- Fill in load, reps and reps in reserve as you go. Entries save automatically.
- **Workout notes** at the end of each session takes how long the workout took, in hours and minutes, and notes on the session as a whole. The **History** tab lists each day with its duration and notes.
- On a lifting day, **Session order** lists the exercises in the order you do them. Move them, or pair two lifts to alternate their work sets; each exercise keeps its own rest timer, so both lifts of a pair can rest at once. Tuesday suggests pairing the bench press with pull-ups or lat pulldowns. The set list and the voice prompt follow the order you pick, and **Muscle groups** goes back to the plan order.
- Set **Born** (year and month) at the top of the page to see heart-rate targets on the cardio days.
- The log is saved in the browser you use and is not sent anywhere. Clearing the browser's site data erases it. Use **Export log** on the **History** tab to keep a backup or to move the log to another device, and **Import a file…** on the same tab to load it there.
- The page also shows codekiln's published log, from `data/log.json`, on every date your browser has no session of its own.

## Coaching by voice

1. On the **Session** tab, open **Voice session** and press **Copy prompt**.
2. Paste it into a new chat in ChatGPT, or any assistant with a voice mode, send it, then switch to voice.
3. Say "starting" and "done, 135 for 8, two left" as you go. When you say "wrap up", the assistant gives a JSON report.
4. Paste the report into **Import the session report** on the **Session** tab, or save it as a file and use **Import a file…** on the **History** tab.

The prompt includes the day's plan and what you logged last time, so copy a fresh one for each workout.

## Make your own copy

You can run your own copy of this site, with your own plan, for free on GitHub Pages. You need a GitHub account.

1. **Fork the repository.** Sign in to GitHub, open [github.com/codekiln/workouts](https://github.com/codekiln/workouts), press **Fork** at the top right, then **Create fork**. You now have `github.com/<your-username>/workouts`.
2. **Turn on GitHub Pages.** In your fork, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, and press **Save**.
3. **Open your site.** After a minute or two, the top of the Pages settings shows its address, `https://<your-username>.github.io/workouts/`. Refresh the settings page if the address isn't there yet.

Each change you commit to `main` republishes the site within a couple of minutes.

Your log does not carry over to your copy, because each site address keeps its own log. To bring it along, press **Export log** on the **History** tab of this site, then **Import a file…** on the same tab of yours.

Your copy shows codekiln's published log until you replace or delete `data/log.json`. To show no published log, delete the file, or set `PUBLISHED_LOG` in `static.js` to `""`.

### Changing the plan

Edit a file on GitHub by opening it, pressing the pencil icon, and then **Commit changes**. Or clone your fork and ask an AI coding assistant to make the change; the [Files](#files) section tells it where each part lives.

- **The header:** "codekiln's training week" is in `index.html`.
- **The fork badge:** the link at the top of `index.html` points to this repository. Point it to your fork if you'd like visitors to copy yours.
- **A day's exercises:** each day in `PLAN` in `app.js` has a weekday `wd`, a `title`, a `kind` (`lift`, `cardio` or `rest`), a time budget `time`, an `intro`, `mob: true` to add the mobility circuit, a list of `blocks`, one per exercise, and optional `extras` for work the plan names without a set dose. A block has:
  - `ex`: an exercise id from `EX`
  - `grp` and `role`: the muscle group and the block's part in it, such as `Quadriceps` and `Compound`
  - `alt`: ids the page offers as swaps, with `over` changing fields for one of them, such as `{rfess:{perSide:true}}`
  - `sets` (or a range `sets` to `sets2`), `unit` (`reps`, `sec`, `min` or `rounds`), and the range `min` to `max`
  - `rest`: the rest between work sets in seconds, as `[shortest, longest]`
  - `perSide`, `optional`, `label`, `cue` and `note`, as needed
- **A new exercise:** add an entry to `EX` with a new id, a `name`, a `kind` (`strength`, `hold`, `cardio` or `mobility`), `compound: true` for a compound lift, `bar: true` for a barbell lift, the muscles it works in `m` (main muscles in `p`, others in `s`), and `setup`, `practice` and `cues` text. A description in `DESC`, photos in `PHOTOS`, equipment in `EXEQ` and demonstration links in `vids` and `ref` are optional. Then use the id in a block.
- **Which weekday is Day 1:** `dayFor` and `weekStart` in `app.js` map weekdays to `D1` to `D7`, and each day's `wd` names its weekday.
- **Quiz questions:** `QUIZ` in `app.js`. The first option in each question's `o` list is the right answer; the page shuffles them. Muscle questions are made from `MUS`.

## Files

`index.html`, `style.css` and `app.js` are made from codekiln's Workouts artifact on claude.ai by `tools/sync_from_artifact.py`, and `data/log.json` from the artifact's log by `tools/publish_log.py`. In a fork, edit them directly.

- `index.html`: the page layout
- `style.css`: styles, with light and dark themes
- `app.js`: everything else
  - `EX`: the exercise library (setup, movement, cues, muscles, demonstration links)
  - `DESC`: plain-language description of each exercise
  - `EQUIP` and `EXEQ`: the equipment, and which exercises use it
  - `PLAN`: the seven days, each a list of blocks with sets, rep range and rest
  - `ORDER_SUGGEST`: the session order **Session order** suggests for a day, with the reason it shows
  - `MOB_BLOCKS`: the mobility circuit
  - `HVID`: the chapters of Huberman's Day 2, 4 and 7 videos, with transcripts and the exercises each shows
  - `CITE` and `KLOC`: where each rule is in the book, as links to codekiln's notes and Kindle locations
  - `MUS`: the muscles view; `GLOSS`: the terms
  - `QUIZ`: quiz questions; `FSRS_W`: the spaced-repetition settings for **Review**
  - `voicePrompt`: the voice-coaching prompt
- `shim.js`: the log, kept in the browser's `localStorage` under the key `wk.log.v1`. It provides the `window.claude` database and downloads that `app.js` uses on claude.ai, and the export and import. Sessions from the published log show for dates the browser has no session of its own; they aren't saved in the browser or exported.
- `static.js`: what differs from the artifact: video chapters open YouTube at their start time, the **Born** field, **Export log** and **Import a file…** on the **History** tab, and `PUBLISHED_LOG`, the published log's path, loaded on every visit. It starts the page.
- `data/log.json`: the published log, a `workouts-log` file with sessions only
- `static.css`: styles for the fork badge, the **Born** field and the video chapter links
- `img/`: exercise photos from Wikimedia Commons; each photo's author and licence are in its caption on the page
- `tools/sync_from_artifact.py`: rebuilds `index.html`, `style.css` and `app.js` from the artifact. Save the artifact's HTML to a file, then run `python3 -I tools/sync_from_artifact.py path/to/artifact.html` from the repository root. It stops without writing anything when the artifact has changed in a way it can't convert, and names the part.
- `tools/photos.json`: which file in `img/` holds each Wikimedia Commons photo the artifact uses. A photo missing from it is left off the page, with a warning from the script.
- `tools/publish_log.py`: rebuilds `data/log.json` from the artifact's log. Save each of the artifact's `sessions/YYYY-MM-DD` documents to a folder as `YYYY-MM-DD.json`, then run `python3 -I tools/publish_log.py path/to/folder` from the repository root. It writes sessions only, without the exercise in progress or running rest timers, and leaves out birth year and month.

## Log format

**Export log** saves a file like this. **Import a file…** accepts the same shape, and also a voice session report.

```json
{
  "type": "workouts-log",
  "version": 1,
  "sessions": {
    "2026-11-08": {
      "date": "2026-11-08",
      "day": "D2",
      "ex": {
        "back-squat": {
          "warmups": [{ "load": 55, "reps": 8 }],
          "sets": [{ "load": 135, "reps": 8, "rir": 2 }]
        }
      },
      "notes": "left knee a bit stiff",
      "durMin": 72,
      "steps": 7200,
      "sleep": 7.5,
      "bw": 180
    }
  },
  "quiz": {},
  "quiznotes": {},
  "srs": {},
  "srslog": {},
  "settings": {
    "main": {
      "unit": "lb",
      "birthYear": 1990,
      "birthMonth": 4,
      "order": { "D4": { "view": "order", "seq": [["bench", "pull-up"], ["dumbbell-fly"], ["dip"], ["dumbbell-row"], ["back-ext"], ["hanging-leg-raise"]] } }
    }
  }
}
```

- `day` is `D1` (Saturday) to `D7` (Friday).
- Keys under `ex` are the exercise ids in `EX`, such as `back-squat`, `bench` or `easy-run`.
- Lifts use `load`, `reps` and `rir`. Barbell lifts also keep the plates per side in `side` and the bar's weight in `barw`. Holds use `sec`. Cardio uses `min` or `rounds`, with `hr` and `note`. Timed rests are in `rests`. Rest timers still running are in `restsNow`, keyed by exercise id; sessions logged before per-exercise timers keep one as `restNow`.
- `quiz` holds each finished quiz round, `srs` each **Review** card's schedule, `srslog` each rating, and `quiznotes` the notes written under quiz questions.
- `notes` and `durMin` are the day's notes and the workout's duration in minutes, from **Workout notes**.
- `settings.main.order` holds each lifting day's session order: `view` is `order` while **Session order** is showing, and `seq` lists the steps by exercise id, one id for straight sets and two for an alternating pair.
- Every part but `type` is optional, so a file from before **Review** existed still imports.
- Importing replaces any date or document that is in the file and keeps the rest.
