# CLAUDE.md — Project Context

## Ignored folders
The `development/` folder is listed in `.gitignore` and contains scratch/working files only. **Claude should ignore everything inside `development/` unless explicitly asked to look at it.**

---

## Project: Harmonic Tension Experiment (LMTA)

A music psychology research web app built for **Aušrinė Butvydaitė**, a 3rd-year bachelor student at the Lithuanian Academy of Music and Theatre (LMTA). The research topic is *"The Phenomenon of Harmonic Tension: Concept Outlines in Different Theoretical Models"* (supervisor: Rytis Ambrazavičius). Deployed at `misc.lmta.lt`.

### Purpose
Participants complete a multi-stage online experiment to measure how they perceive musical tension in real-time while listening to a musical excerpt (~1 min).

### Flow (single-page app, stages shown/hidden via CSS)
1. **Stage 1** — Introduction and instructions (in Lithuanian)
2. **Stage 2** — Questionnaire: 10 questions about the participant's musical background (age, years of training, education level, composing experience, concert attendance, self-identification as musician, etc.)
3. **Stage 3** — Pilot/practice test: listen to audio and drag a slider (Low → High tension) in real-time
4. **Stage 4** — Main test: same as pilot but with the actual musical excerpt, plus a final question ("have you heard this piece before?")
5. **Stage 5** — Thank you page
- **Results page** — Admin-only (password: `lmta`), shows all participant responses in a DataTable with CSV export (separate variants for Windows and Mac encodings)

### Tech stack
- **Frontend**: Single-page HTML, Bootstrap 5, jQuery, DataTables (responsive)
- **Backend**: Node.js + Express, file-based storage (`results.json`)
- **Data collection**: Slider position sampled every 500ms during audio playback, producing a real-time tension curve per participant
- **Language**: Lithuanian UI, deployed on LMTA infrastructure

### Key files (production, outside `development/`)
- `server/` — Node.js/Express backend
  - `server.js` — main server (POST `/tension/server/save-results`, GET `/tension/server/get-results`)
  - `results.json` — gitignored, stores all participant data
- `tension/` (or root static folder) — frontend HTML served statically

### Data schema (per participant entry in results.json)
```json
{
  "question1": "...",   // age
  "question2": "...",   // age started music
  "question3": "...",   // years of private lessons
  "question4": "...",   // years of daily practice
  "question5": "...",   // current practice time (select)
  "question6": "...",   // music-related college courses (yes/no)
  "question7": "...",   // highest music education (select)
  "question8": "...",   // composing experience (select)
  "question9": "...",   // concerts attended last 12 months (select)
  "question10": "...",  // self-identification as musician (select)
  "mainTensionData": [0.5, 0.6, ...],  // slider values every 500ms
  "heardBefore": "yes" | "no",
  "timestamp": "2025-05-26T..."
}
```

### Known issue to be aware of
`server_20250526.js` (in `development/`, scratch copy) validates `questionnaireAnswers.length !== 8`, but the current frontend has **10 questions**. Check that the production `server/server.js` validates for 10 answers, not 8.
