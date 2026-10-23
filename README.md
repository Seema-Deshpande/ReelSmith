# Reelsmith (MVP)

Upload a video, describe the edit in plain language, approve the plan, and get back a captioned vertical clip ready for Reels, TikTok or Shorts.

> Status: spec-first MVP, written in Node + TypeScript. The code is  written for the backend; no frontend yet, so the instructions below describe the target.

## How it works

1. **Upload** a video and a prompt (mobile friendly web page).
2. **Probe + transcribe**: ffprobe reads the video; Whisper returns word timestamps. When framing is `follow_subject`, a detector also finds the main subject in sampled frames (see [Subject tracking](#subject-tracking)).
3. **Plan**: Claude reads your prompt and the transcript and returns a JSON edit plan (segments, captions, framing, audio). Without an API key a simple heuristic planner is used instead.
4. **Approve**: you see the plan, tweak toggles, or ask for changes in plain language ("make it 15 seconds").
5. **Render**: FFmpeg cuts the segments, drops the silences, reframes to the platform size and levels the audio. Word-highlight captions are planned but **not burned in yet** (see [Rendering](#rendering)).
6. **Download or share** the MP4.

## Run it

Requirements: Node 22+, FFmpeg and ffprobe on your PATH.

```bash
npm install
cp .env.example .env     # add ANTHROPIC_API_KEY and OPENAI_API_KEY
npm run build            # compiles src/*.ts to dist/
npm start                # http://localhost:3000
npm run dev              # alternative: tsx watch, restarts on change
```

No keys yet? Run fully offline with fake speech and the simple planner:

```bash
TRANSCRIBE_PROVIDER=mock PLANNER_PROVIDER=heuristic npm start
npm run smoke            # in a second terminal: end-to-end test
```

Environment variables (see `.env.example`):

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Claude planner |
| `OPENAI_API_KEY` | Whisper transcription |
| `TRANSCRIBE_PROVIDER` | `mock` for fake speech, otherwise Whisper |
| `PLANNER_PROVIDER` | `heuristic` for the simple planner, otherwise Claude |

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/jobs` | multipart: `video`, `prompt`, `platform`, optional `language`, optional `targetDurationS` (seconds) |
| GET | `/api/jobs/:id` | status, progress, plan, estimate, output |
| POST | `/api/jobs/:id/revise` | `{ "feedback": "make it 15 seconds" }` makes a new plan version |
| POST | `/api/jobs/:id/approve` | optional switches (`captionsOn`, `trimSilence`, `levelAudio`, `framing`); approves the newest plan and queues the job |
| GET | `/api/jobs/:id/video` | the MP4 (`?download=1` to save) |
| DELETE | `/api/jobs/:id` | remove the job and its files |

Statuses: `analyzing`, `awaiting_approval`, `queued`, `rendering`, `done`, `failed`.

## Layout

Requests flow through layers, and each layer only talks to the one below it: **route → middleware → controller → service → queries → database**.

```
package.json            scripts: dev, build, start, typecheck, smoke, db:*
tsconfig.json           compiler options (output in dist/)
db/migrations/          schema migrations (node-pg-migrate), seed.sql, tests/smoke.sql
scripts/db.mjs          helper behind the npm run db:* scripts
public/index.html       mobile friendly UI

src/server.ts           starts the server and shuts it down cleanly
src/app.ts              builds the Express app (middleware, routes, error handling)

src/config/             the app's settings and setup:
                        index.ts (settings from environment variables),
                        database.ts (Postgres connection pool),
                        presets.ts (platform sizes and length limits)

src/helpers/            small reusable functions used across the layers:
                        env.ts (read env variables), errors.ts (HttpError),
                        duration.ts (output length rules), checkPlan.ts (plan safety check),
                        storage.ts (files on disk; swap for S3/R2 later),
                        jobResponse.ts (database rows to API JSON),
                        renderFilters.ts (the FFmpeg recipe), runFfmpeg.ts (runs FFmpeg with progress)

src/routes/             URL to controller wiring (jobs.routes.ts, index.ts)
src/middleware/         asyncHandler, validate (zod), upload (multer), errorHandler
src/controllers/        HTTP only: read the request, call a service, send the response
src/services/           business rules and orchestration (jobs.service.ts)
src/queries/            SQL only (jobs.queries.ts)
src/types/              TypeScript types for database rows and data we save (job.types.ts)
src/schemas/            zod schemas for requests and the edit plan

Services in src/services/: pipeline, probe, silence, transcribe (+ whisper, local), planner (+ heuristic),
feedback.heuristic, approval (revise and approve), render and render.queue.
Still to add: track (subject tracking) and captions (burned-in word highlights)
```

Adding an endpoint: add a zod schema in `schemas/`, a query in `queries/`, a function in the service, a controller function, and one line in the routes file.

## Data model

The MVP keeps this in memory and on local disk. The diagram is the normalized target schema for PostgreSQL once jobs move out of process. `USER` only appears once authentication is added.

```mermaid
erDiagram
    USER ||--o{ JOB : submits
    JOB ||--o| VIDEO_ASSET : "has source"
    JOB ||--o| TRANSCRIPT : has
    TRANSCRIPT ||--|{ WORD : contains
    JOB ||--|{ PLAN : "has versions"
    PLAN ||--|{ SEGMENT : "cuts into"
    SEGMENT ||--o{ CROP_KEYFRAME : "framed by"
    PLAN ||--o| CAPTION_STYLE : uses
    PLAN ||--o{ REVISION : "changed by"
    JOB ||--o| OUTPUT : produces
    PLAN ||--o{ OUTPUT : "rendered from"

    USER {
        uuid id PK
        string email UK
        timestamp created_at
    }
    JOB {
        uuid id PK
        uuid user_id FK "nullable in MVP"
        string prompt
        string platform "reels, tiktok, shorts"
        string language
        float target_duration_s "output length: chosen by the user or by the pipeline"
        string status "analyzing, awaiting_approval, queued, rendering, done, failed"
        int progress
        string error
        timestamp created_at
        timestamp expires_at
    }
    VIDEO_ASSET {
        uuid id PK
        uuid job_id FK, UK
        string storage_key "local path or S3/R2 key"
        float duration_s
        int width
        int height
        float fps
        boolean has_audio
    }
    TRANSCRIPT {
        uuid id PK
        uuid job_id FK, UK
        string provider "whisper or mock"
        string language
    }
    WORD {
        uuid id PK
        uuid transcript_id FK
        int idx
        string text
        float start_s
        float end_s
    }
    PLAN {
        uuid id PK
        uuid job_id FK
        int version "unique per job"
        string planner "claude or heuristic"
        string framing "follow_subject, center_crop or blurred_fit"
        boolean captions_on
        boolean trim_silence
        boolean level_audio
        float target_duration_s
        boolean approved
        timestamp created_at
    }
    SEGMENT {
        uuid id PK
        uuid plan_id FK
        int position
        float start_s
        float end_s
    }
    CROP_KEYFRAME {
        uuid id PK
        uuid segment_id FK
        float t_s "seconds from segment start, unique per segment"
        float center_x "0 to 1 of source width"
        float center_y "0 to 1 of source height"
    }
    CAPTION_STYLE {
        uuid id PK
        uuid plan_id FK, UK
        string font
        string highlight_color
        string position
    }
    REVISION {
        uuid id PK
        uuid plan_id FK "plan created by this feedback"
        string feedback "plain language request"
        timestamp created_at
    }
    OUTPUT {
        uuid id PK
        uuid job_id FK, UK
        uuid plan_id FK "plan version rendered"
        string storage_key
        float duration_s
        int size_bytes
        timestamp created_at
    }
```

Notes:
- `PLAN` is versioned: each `/revise` call creates a new plan row plus a `REVISION` row holding the feedback, and the approved version is the one rendered. `(job_id, version)` is unique.
- `WORD` rows drive both the planner prompt and the highlighted captions in `src/ass.ts`. `(transcript_id, idx)` is unique.
- `SEGMENT` order comes from `position`, unique per plan.
- `CROP_KEYFRAME` rows hold the smoothed crop path for a segment and only exist when `framing` is `follow_subject`.
- `expires_at` backs the cleanup task that deletes old jobs and files; deletes cascade from `JOB`.

## What happens after an upload

The pipeline (`src/services/pipeline.service.ts`) runs these steps in the background. Each is one small function.

| Step | What it does | Progress |
|---|---|---|
| probe | ffprobe reads length, size, fps and audio; saved in `video_assets` | 30 |
| silence | listens to the audio and finds the stretches with no sound; saved in `video_assets.silences` | 35 |
| duration | decides the output length (see below) | 40 |
| transcribe | turns speech into timed words; saved in `transcripts` and `words` | 60 |
| plan | makes the edit plan, checks it, saves `plans`, `segments` and `caption_styles`; status becomes `awaiting_approval` | 100 |

Any failure sets the status to `failed` with a plain-language reason in `error`.

**Providers** (set in `.env`):

- `TRANSCRIBE_PROVIDER=mock` makes up a repeatable transcript (sentences with pauses). Videos with no audio get no words.
- `TRANSCRIBE_PROVIDER=whisper` uses OpenAI Whisper (`src/services/transcribe.whisper.ts`). FFmpeg takes the sound out as a small mono MP3, Whisper returns every word with its time, and the temporary MP3 is deleted. It needs `OPENAI_API_KEY`, costs a small amount per minute of audio, and **sends the video's audio to OpenAI**. Videos with no sound never call OpenAI. The job's `language` (for example `en-US`) is sent as `en`; with no language, Whisper detects it. Audio over 25 MB (about 100 minutes) is rejected. Automatic retries are off, so errors show at once.
- **Free backup:** if OpenAI Whisper fails for any reason (no credits, bad key, OpenAI down), the pipeline tries local Whisper instead. If both fail, the job fails and the message says what went wrong with each.
- `TRANSCRIBE_PROVIDER=local` uses local Whisper on purpose (`src/services/transcribe.local.ts`, whisper.cpp). It is free and the audio never leaves your machine, but it is slower. Set it up once with `npm run setup:whisper`, which installs `whisper.cpp` with Homebrew and downloads the multilingual `base` model (about 150 MB) into `models/` (not committed). `WHISPER_CPP_BIN` and `WHISPER_CPP_MODEL` can point to a different program or model.
- `GET /api/jobs/:id` shows `transcriptProvider` (`mock`, `whisper` or `whisper-local`) so you can see who made the words.
- `PLANNER_PROVIDER=heuristic` uses simple rules: group words into phrases at pauses longer than 0.6 s, **cut the measured silences out of those phrases**, keep phrases from the start until the target length is used up, and drop the pauses between them. With no speech it keeps the start of the video and turns captions off. It ignores the prompt. `claude` is not built yet.
- **Why silences are measured from the audio:** whisper.cpp reports word times back to back, with no gaps, so a pause is absorbed into the word before it (a 1.4 s pause showed up as a 1.5 s "Tip"). Looking for gaps between words finds nothing. FFmpeg's `silencedetect` (`src/services/silence.service.ts`) measures the real quiet stretches instead, and the planner cuts those out whichever transcript provider was used.
- **Known limit:** the word times themselves are still only approximate with local Whisper. A word can be placed at the wrong moment (in the sample video "short" is timed at 6.99 s although it is spoken near 5.2 s). The cuts are right, but caption timing needs care in the render step.

Every plan goes through `src/helpers/checkPlan.ts` before it is saved. It rejects empty plans, segments that end before they start or overlap, segments past the end of the video, and plans longer than the platform allows.

## Revising and approving a plan

A job that is `awaiting_approval` can be changed or accepted. Both endpoints answer `409` for a job in any other status, and both return the updated job.

- **Revise** (`POST /api/jobs/:id/revise`, `{ "feedback": "..." }`) makes a **new plan version** and saves the feedback in `revisions`. Anything you do not mention stays as it was, so "no captions" followed by "make it 20 seconds" keeps captions off. Unclear feedback gets a `400` that lists what is understood and changes nothing.
- **Approve** (`POST /api/jobs/:id/approve`, optional switches) marks the newest plan approved and sets the job to `queued`. Switches you send are applied first. Rendering starts from `queued` in the next step; until then a queued job just waits.
- Both lock the job's row while they work, so two requests at the same time cannot both change it.

**What the rule-based planner understands** (`src/services/feedback.heuristic.ts`; the Claude planner will understand much more). Several can be combined in one message.

| Say something like | Effect |
|---|---|
| "make it 15 seconds", "20s", "2 minutes" | new output length (never longer than the video or the platform allows) |
| "shorter" / "longer" | half / one and a half times the current length |
| "no captions", "without captions" / "add captions" | captions off / on |
| "keep the pauses" / "trim the silence" | silence trimming off / on |
| "blurred background" / "center crop" | framing |

## Rendering

Approving a plan (`POST /api/jobs/:id/approve`) puts the job in a waiting line (`src/services/render.queue.ts`). One render runs at a time, in the order jobs were approved. The status goes `queued` -> `rendering` -> `done` (or `failed`), and `progress` rises from 0 to 100 while it renders.

The recipe for FFmpeg is written in `src/helpers/renderFilters.ts` as a plain function, and the render itself is in `src/services/render.service.ts`:

1. cut every segment of the plan out of the picture and the sound (with a tiny fade at each cut so there is no click),
2. join the pieces,
3. reframe to the platform's size (1080x1920): `center_crop` enlarges the picture to fill the frame and cuts off the edges; `blurred_fit` shows the whole picture in the middle over a blurred, enlarged copy of itself,
4. level the sound (`loudnorm`, target -16 LUFS) if the plan says so,
5. write an H.264 and AAC MP4 with `faststart`, so it plays everywhere.

A finished job has an `output` block (`durationS`, `sizeBytes`, `captionsBurnedIn`, `videoUrl`). If the render fails, the job is `failed` with a plain message, the details go to the server log, and no half-written clip is kept.

- `GET /api/jobs/:id/video` sends the clip. It supports byte ranges, so a browser can play it and skip around. Add `?download=1` to make the browser save it. It answers `404` until the clip is ready.
- `DELETE /api/jobs/:id` removes the job, its upload and its clip (`204`). A job that is being rendered answers `409`.

**The output is clean.** The clip contains only the user's video and the edits they asked for: no watermark, logo, badge or extra text of ours, one picture track, at most one sound track, and no tags saying where it came from. The tests check this (see [Testing](#testing)).

**Captions are not burned in yet.** The plan can have captions switched on, but the clip will not have them, and `output.captionsBurnedIn` says `false`. The reason is the FFmpeg build here: Homebrew's standard `ffmpeg` has no `subtitles`/`ass` filter (no libass). The usual fix is `brew install ffmpeg-full`, which installs next to the standard one without replacing it, and a setting to point the app at it. A normal server install of FFmpeg (Debian, Ubuntu) already includes libass.

## Output length

The output clip can never be longer than the platform allows or longer than the source video. Limits and preset lengths per platform live in `src/config/presets.ts`.

- **User gives a length** (`targetDurationS` on upload): it must be within the platform limit (otherwise `400`). If the video is shorter, the length is cut down to the video's length.
- **User gives no length**: the pipeline picks the largest preset choice that is not above the platform default (30 s) and fits the video. A 60 s video on Reels gets 30 s. A 3 s clip gets 3 s.
- **Choices**: once the video is probed, `GET /api/jobs/:id` returns `video` (length, size, fps, audio), `targetDurationS` and `durationChoicesS` (the preset lengths that fit this video, for example `[15, 30, 60]`), so the UI can show them.

The rules are in `src/helpers/duration.ts`.

## Subject tracking

Design for replacing the plain center crop with a crop that follows the main subject. It stays inside the Node + TypeScript stack, with no Python sidecar.

**Pipeline** (`src/track.ts`, run after the plan is approved so only kept segments are analysed):

1. **Sample**: FFmpeg extracts frames at 4 fps from each segment, scaled to 360p, so detection cost does not depend on the source resolution.
2. **Detect**: a small face/person detector runs through `onnxruntime-node` on each frame and returns boxes with confidence scores.
3. **Pick the subject**: choose the largest confident face, and stick with it across frames (match by box overlap) so the crop does not jump between people. If the transcript marks different speakers later, this is where speaker-aware switching would plug in.
4. **Smooth**: apply an exponential moving average, a dead zone so small head movements do not move the frame, and a maximum pan speed. Smoothing resets at segment boundaries, where a hard cut is expected.
5. **Simplify**: reduce the path to a few keyframes per segment (Ramer-Douglas-Peucker) so the FFmpeg expression stays short. The keyframes are stored as `CROP_KEYFRAME` rows.
6. **Render**: `src/render.ts` builds a `crop` filter whose `x` and `y` interpolate linearly between keyframes, clamped to the frame, then scales to the platform size.

**Fallbacks**:

- No subject found in a segment: use `center_crop` for that segment.
- Subject wider than the target crop (a group shot): use `blurred_fit` for that segment.
- Detector or model fails: log the error and render with `center_crop`. Tracking never fails the job.

**Plan and UI**: `follow_subject` becomes the default `framing` value. The approval screen keeps a toggle to switch back to `center_crop` or `blurred_fit`. The planner can also pick it from a prompt such as "keep me in frame".

**Config**: `TRACK_PROVIDER=off|onnx` (use `off` in the offline smoke test), `TRACK_FPS` (default 4) and the model path.

**Testing**: the smoke test uses a short clip with a face moving left to right and asserts the crop keyframes move in the same direction. Smoothing and simplification are pure functions with unit tests.

**Open questions**: which detector model and licence to ship, and whether to use multiple subjects when two people are speaking.

## Testing

```bash
npm test
```

The tests call the real server over HTTP with Playwright (no browser needed). They use their own database (`reelsmith_test`, created and migrated automatically), their own upload folder and their own port, so your development data is never touched. You need Postgres and FFmpeg installed.

- **`api` tests** use the free mock transcript and cover uploads, the pipeline, revising and approving, and the rule-based planner.
- **`whisper-local` test** sends real speech through local Whisper and checks that the plan cuts the pauses. It is skipped if local Whisper is not set up (`npm run setup:whisper`).

**The sample video** (`tests/assets/sample-talk.mp4`, 161 KB, saved in git) is 640x360 at 15 fps and 18.6 s long. The picture is FFmpeg's `testsrc` pattern with a clock in the middle, so you can see which second you are looking at. The sound is a computer voice reading five sentences. Where the sound is:

```
speech   0.0-2.0 | 3.5-5.5 | 7.0-9.1 | 10.5-12.5 | 14.0-15.0 | quiet until 17.0
pause         2.0-3.5   5.5-7.0   9.1-10.5   12.5-14.0
```

Rebuild it with `npm run make:test-video` (macOS only, because it uses the `say` command). To try it by hand, upload it with `curl -F "video=@tests/assets/sample-talk.mp4;type=video/mp4" -F prompt=test -F platform=reels http://localhost:3000/api/jobs`.

## Before real users

This MVP keeps jobs on local disk and runs renders in-process. For production:

- Replace the in-process queue with BullMQ and Redis, and run render workers separately from the API.
- Store uploads and outputs in S3 or R2 (signed URL uploads) instead of local disk.
- Add authentication, per-user quotas and rate limiting, and billing if you charge.
- Put the app behind HTTPS and add error tracking (for example Sentry).
- Check each platform's current length limits and update `src/presets.ts`.
- Only add music from royalty-free sources.

## Known limits

- Reframing follows one subject at a time (see [Subject tracking](#subject-tracking)). It falls back to a center crop or blurred-background fit when no subject is found, and it does not switch between speakers yet.
- Captions are not burned into clips yet (see [Rendering](#rendering)).
- Silences are cut only from the stretches of the video where the transcript has speech. Video with constant background noise has no measurable silence, so nothing is cut from it.
- Renders run inside the server, one at a time. If the server restarts, a job that was queued or rendering is not picked up again.
- Instagram does not allow arbitrary apps to publish for personal accounts, so the app offers download and the phone's share sheet.
