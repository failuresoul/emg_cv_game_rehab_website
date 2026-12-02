# Changelog

All notable changes to MuVi Rehab (code name MotionLab). The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed (warm-up results save the target actually used)

- A shortened exercise (test settings) saved the full target of 10, so 4 of 4 reps read as "goal not reached". `ExerciseResult.targetReps` now carries the target used, and `toWarmupPayload` saves it as `target_reps`.

### Fixed (warm-up shoulder raises; a slower difficulty climb)

- **The forward and side raises count again.** A webcam above the screen, with the elbow below the picture, reads a relaxed arm as 40–60°, so the fixed 30° rest line was never reached and no repetition counted. The raises now learn the patient's own rest: once the arm holds still for 1 s (within 8°, below 65°), the rest line moves to just above it, and the target moves up if needed so that a repetition is still a lift of at least 25° (`AdaptiveRest` in `web/src/warmup/repCounter.ts`). The gauge shows the lines in use. Replaying `shadik_full.json`: the forward raise counts 3 of 3 (was 0).
- **A side raise no longer counts as a forward raise, nor the other way round.** The direction (plane) was measured from the elbow, which the webcam often only guesses: in `shadik_full.json` it read about 45° for both raises. It is now measured from shoulder to wrist (`web/src/vision/angles.ts`), which separates them clearly: forward raises 70–96°, side raises 22–50°. Both raises now *require* their plane (forward 60°–150°, side −45°–55°). A raise made mostly in the wrong direction is not counted, and the patient sees "Not counted: raise your arm forward, in front of you" (or "…out to the side"). Replaying the recorded forward raises: 3 of 3 count as forward raises, and 0 of 3 as side raises.
- **The forward reach starts from the patient's own start position.** A webcam judges depth poorly: in `shadik_full.json` a hand resting on the desk read 0.7 of the arm forward, so the fixed 0.4 start line ("Bring your hand back to begin") was rarely reached. The reach now learns where the hand is held still (up to 0.65), and a reach must go at least 0.15 of the arm further. The instructions ask the patient to hold the hand still near the shoulder.
- **The two raises no longer look alike in the demo.** The forward raise, elbow bend and forward reach are drawn from the side (with a nose to show the facing direction); the side raise from the front, with both shoulders. A caption says which view it is.
- **Difficulty climbs slowly.** The first warm-up uses the gentle targets. Each successful session (9/10 or better, under 20% leaning) raises a target by one step, a fifth of the way from gentle to standard, so the standard target comes on the sixth session at the earliest. Past standard, steps are halved. Struggling still lowers it by one step, never below gentle (`web/src/warmup/personalise.ts`).

### Fixed (the collaborating university)

- **The collaborator is the University of Southern Queensland (UniSQ), Australia,** not The University of Queensland: the name, short name (UniSQ) and logo (`web/public/logos/unisq.svg`, replacing `uq.png`) in `web/src/config/project.ts`, so every page, the footer, the credit line and both Word documents follow.
- **Dr. Md. Abdul Awal:** Lecturer, Electrical and Electronic Engineering, University of Southern Queensland (was "Postdoctoral Fellow").
- English sentences read "in collaboration with the University of Southern Queensland"; the README, demo script, day logs, demo narration and tests are updated.

### Changed (EMG serial link: 115200 baud)

- **The link runs at 115200 baud instead of 230400.** On the project's ESP32 board, 230400 garbled bytes inside lines, while 115200 was clean. Changed together in the firmware (`BAUD`), the browser (`BAUD_RATE` in `web/src/emg/serial.ts`), the mock board, `analysis/tools/serial_rate.py`, the protocol examples, the docs and both Word documents.
  - **Capacity:** 500 Hz uses about 7 KB/s of the link's 11.5 KB/s. Above about 700 Hz the firmware reports the samples it cannot send as dropped.
  - **A test** checks that the firmware, the browser and the tool use one speed.
- **The `SLOW_SERIAL_TEST` bench switch was removed.**
- **Calibration accepts an MVC from 2 × the rest mean (was 3 ×):** the sensor's envelope rests at about 200 mV, so a clear bench squeeze (rest 203 mV, efforts about 540 mV) was refused as "too small". The message now also suggests turning the gain up. Admin → System → EMG settings still changes it.
- **Values at once after a reset (`PLOT_AT_START 1`, now the default):** like a plain `analogRead` sketch, the Serial Monitor shows `raw_mV:…` lines and the Serial Plotter draws with nothing to type. The app ignores these lines; its `START` switches to the protocol.

### Added (firmware: Serial Plotter)

- **`PLOT ON` / `PLOT OFF`** in `firmware/emg_stream/emg_stream.ino`, for the Arduino IDE's Serial Plotter:
  - `raw_mV`, `envelope_mV` (a 50 ms moving average), `saturation_mV` (a 3000 mV line) and `zero`, 100 points a second, without status lines;
  - `START` (the browser's command) and every reset return to the normal protocol, so the app is unaffected;
  - documented in `firmware/README.md` and `docs/hardware-day.md`, with tests and protocol examples.

### Changed (Day 20: the internal code name removed)

- **"MotionLab" is gone** from the identifiers, configs and docs; everything uses `muvi`:
  - the database file `data/muvi.db`;
  - the browser keys `muvi_token`, `muvi.gameQueue.*` and `muvi.summarySession`;
  - the default admin `admin@muvi.local`;
  - the Docker user `muvi`, and the development stack `muvi-rehab-dev`;
  - texts in the docs, the scripts and the metric catalogue.
- **Automatic migration:**
  - when the app opens its database, an old `motionlab.db` (with its WAL and shared-memory files) is renamed to `muvi.db` if `muvi.db` does not exist yet (`server/app/core/db.py`);
  - a login saved under the old browser key is moved, so nobody is logged out, and a game queue saved under the old key is still read;
  - tests cover both.
- **Kept on purpose:** the old names only inside that migration code, and in the tests that check the old name never appears on screen. The history (this changelog, the day logs) is left as written.

### Changed (Day 20, task 6: the release candidate's review)

- **Old version mentions:** the admin guide said v0.1, and the API contract's health example said 0.1.0. `demo-script.md` is labelled as the historical v0.1 demo.
- **`pending-manual-checks.md`:** one ordered list, in the order to do things.
- **`docs/day-logs/day-20.md`.**

### Added (Day 20, task 5: the manual testing guide)

- **`docs/MuVi_Rehab_Testing_Guide.docx`:** A4, title page, contents, page numbers.
  - **130 tests in 16 sections:** from the set-up through the session, AI, LLM, EMG, replay, validation tools, error cases and the final v1.0.0 checklist.
  - **Each test is a table row:** ID, what to do, expected, a screenshot thumbnail, Pass/Fail boxes and notes.
- **Built by `tools/docs/build_testing_guide.py`** in the same docs environment. Every on-screen label is looked up by its key in `web/src/i18n/en.ts`, and the build fails if a key is missing. Numbers come from the code and configs (for example the EMG settings and `PAIN_FLAG_MIN`).
- **One command:** `scripts/docs/make_testing_guide.ps1` builds the guide, fills the contents and counts pages with Word, and reads the guide back.

### Fixed

- **Login after too many attempts:** after 5 failed logins in 15 minutes the login page said "We could not log you in"; it now says "Too many attempts. Please wait a moment and try again." (the server's 429), with a test.

### Added (Day 20, task 4: the technical report)

- **`docs/MuVi_Rehab_Technical_Report.docx`:** A4, title page, contents, numbered headings, page numbers, figure and table captions, screenshots and diagrams.
  - **Chapters:** 16, each part described as What / How (with its file) / Why / Alternatives, plus 68 presentation questions.
  - **Appendices:** API endpoints, database tables, settings, glossary and references (marked "verify").
- **Built by `tools/docs/build_report.py`:** chapters in `report_content.py`. The report reads the identity, version, game specs, metric catalogue, EMG settings, API contract, data dictionary, `.env.example` and results summary from the repository, so no number is typed by hand.
- **One command, `scripts/docs/make_report.ps1`:**
  - creates `tools/docs/.venv` with `tools/docs/requirements.txt` (python-docx 1.1.2, not a server dependency);
  - builds the report;
  - fills the contents and counts pages with Word;
  - reads the report back.

### Fixed

- **`docs/methods-draft.md`:** warm-up counting uses a median and moving-average filter (`angleFilter.ts`), not the one-euro filter, which smooths only the cursor and the pinch level.

### Added (Day 20, task 3: the README)

- **README.md:** brought up to date (1.0.0-rc1, nine games, the adaptive engine, feedback reports and the muscle sensor were still described as planned) and extended:
  - badges, a hero screenshot and the About section;
  - key features with screenshots, how a session works (steps and a sequence diagram), and a screenshot gallery;
  - the architecture with each component, the technology stack, AI adaptation, LLM feedback, privacy and safety;
  - the full project structure with where each feature is handled;
  - configuration, the API overview, results (labelled, PENDING where not measured), roadmap, citation, acknowledgements and licence placeholders.
- **Screenshots:** `web/e2e/docs/screenshots.spec.ts` and `web/playwright.docs.config.ts` capture 38 screens (test mode, demo data, the replayed camera, the simulated sensor, 1440×900 at 2×) and render the 3 Mermaid diagrams of `docs/architecture.md`. These are not part of the normal test runs.
- **Scripts:**
  - `scripts/docs/make_screenshots.ps1` runs everything with one command;
  - `optimise_images.py` builds the warm-up and games grids and keeps every PNG under 400 KB;
  - `check_readme_links.py` checks every link, image and path.
- **docs/README.md** lists every document.

### Fixed

- **About page:** "Personal feedback reports" was still marked "coming soon"; the unused `PlaceholderPage` was removed.
- **Board simulation badge:** it showed for the browser's own simulated sensor. It now shows only for a real ESP32 in `SIM ON` mode.

### Added (Day 20, task 2: the EMG path ready without hardware)

- **Mock ESP32** (`web/src/emg/mockSerial.ts`): the firmware protocol behind the Web Serial interface, with a configurable rate, noise, lost counters, firmware drops, saturation, a flat line, garbled lines, a slow PONG, unplugging and plugging back in.
- **Whole-path tests** (`hardwarePath.test.ts`): connect, PING/INFO/START, `RATE`, all 9 readiness items (each pass and fail), calibration through `flowReducer`, %MVC, the games' EMG source, unplug → camera fallback, replug → the sensor again.
- **Board simulation:** firmware `SIM ON` data goes through the same path as sensor data. It shows a "Board simulation" badge (session header dot, sensor check, admin session card) and is stored as `quality.device_mode`.
- **`/dev/emg-monitor`** (development only):
  - a live 10 s raw and envelope plot;
  - rate, gaps, drops, saturation, rest SD, %MVC and the 9 readiness items;
  - command buttons and mock-board faults;
  - "Record 30 s CSV" (a guided rest and 3 cued squeezes), saved by the dev-only `/__dev/save-emg` to `analysis/emg/recordings/`.
- **EMG settings:** every threshold in one config (`web/src/emg/emgSettings.json`, the server's copy kept identical by a test).
  - **Admin:** Admin → System → "EMG settings", with defaults, limits and a reset.
  - **API:** `GET /api/emg-settings`, `PUT` and `DELETE /api/admin/emg-settings`.
- **`analysis/emg/emg_validation.py`:** rate, gaps, rest mean and SD, MVC CV% and onset latency from the recordings; PENDING without real data; fills the EMG section of `docs/validation.md`.
- **`docs/hardware-day.md`:** the Day 21 runbook.

### Changed

- **Connecting** sends `PING`, `INFO`, then `START`. The answer to its own `INFO` is not mistaken for a board restart.
- **Firmware:** after `START`, a sample from before the restart is never sent.
- **Protocol fixtures and checks:** `test-lines.txt` covers `OK,SIM,OFF` and `ERR,TOO_LONG`. Tests check that the firmware, the browser's commands, the mock and the docs agree.

## [1.0.0-rc1] - 2026-11-16

Release candidate; no new features. See [docs/release-notes-v1.0.md](docs/release-notes-v1.0.md).

### Added

- **Version 1.0.0-rc1:** in `project.ts` (from `package.json`), `server/pyproject.toml` and `app.__version__`; shown in the footer and the admin's About; `GET /api/version`.
- **Production checks:** with `APP_ENV=production` the server refuses to start with a default or short admin password (< 12) or JWT secret (< 32). Test routes need `APP_ENV=test`; `/dev` pages exist only in development builds.
- **Docker release:**
  - `docker-compose.yml` (server with the `muvi-data` volume, nginx web on 8080);
  - Ollama profiles `ollama` and `gpu` (NVIDIA via WSL 2), a one-shot `ollama-pull` of `qwen3.5:4b`;
  - host Ollama (`OLLAMA_URL=http://host.docker.internal:11434`) or `LLM_PROVIDER=mock`;
  - `.dockerignore` files.
- **Scripts:** `scripts/start.ps1`, `stop.ps1`, `backup.ps1`, `restore.ps1`; `server/scripts/backup_db.py` (online SQLite backup plus an integrity check).
- **Demo data:** four weeks of sessions for the two demo patients, with progress, alerts and template reports; left out of research exports (`include_demo` to include them); `--reset`.
- **Docs:** `install.md`, `install.bn.md`, `known-issues.md`, `llm-model-choice.md`, `release-notes-v1.0.md`; `THIRD_PARTY_NOTICES.md` (generated by `server/scripts/third_party_notices.py`).
- **Tests:** `test_release.py` (version, production refusal, `.env.example` completeness, exact pins), `test_backup_db.py`.

### Changed

- **Dependencies:** pinned exactly in `requirements.txt` and `package.json`.
- **Docker:** the development compose moved to `docker-compose.dev.yml`; `docker-compose.prod.yml` was replaced by `docker-compose.yml`; nginx listens on 8080.
- **`.env.example`:** lists every setting, including `APP_ENV` and `MDC_PATH`.

### Added (Day 19)

- **Validation tools** (development only):
  - `/dev/latency` (stage timings, a flip square, CSV);
  - `/dev/angle-validation` (MediaPipe 3D/2D against a clinometer, CSV).
- **Repeatability visits:** the admin marks the next session as visit 1–3 (warm-up only, standard targets) and exports `visit,metric_id,value`.
- **Analysis** (`analysis/validation/`):
  - `rep_accuracy.py`, through the app's own counters;
  - `stats.py`, with worked-example tests;
  - `run_validation.py` (PENDING sections, provenance, 300 dpi figures, `mdc.json`);
  - `render_docs.py`.
- **Measured MDCs:** `app/core/mdc.py` uses `analysis/results/validation/mdc.json` (never the demo) when its values are usable, with their provenance. The admin's Metrics table shows "measured (n=1, pilot)" or "provisional". `backfill_metrics.py` reports the statuses against them.
- **Docs:**
  - `validation.md`, `architecture.md` (Mermaid) and `methods-draft.md`;
  - `data-dictionary.md` (generated by `server/scripts/data_dictionary.py`);
  - `results-summary.md` (generated);
  - `pending-manual-checks.md`.

### Added (Day 18)

- **Testing without hardware:**
  - **Camera:** replayed landmark recordings and synthetic movements (test mode only).
  - **Recorders:** a landmark recorder and the guided recorder (`/dev/record-guide`).
  - **Test hooks:** `window.__muviTest`.
  - **Server routes:** `APP_ENV=test` adds `/api/test/reset`, `/seed-session` and `/llm`.
- **Playwright end-to-end suites:** auth, admin, patient session, EMG, resilience, Bangla, research and privacy, plus smoke, the recorder and perf. `npm run e2e` (fast), `e2e:full` and `e2e:perf`; `scripts/check.ps1 -E2E`.
- **Contract and performance:**
  - an API contract test against `docs/api-contract.md`;
  - the performance scripts (`analysis/perf/api_perf.py`) and `docs/performance.md`;
  - web coverage with `@vitest/coverage-v8`.
- **Security:** see `docs/security.md`:
  - login rate limit (5 failures per email per 15 minutes);
  - request limits (8 MB, 32 levels of JSON);
  - security headers and a Content-Security-Policy (`npm run check:csp`);
  - a bundle secrets scan (`npm run scan:bundle`);
  - safe error answers;
  - a SQLite busy timeout and WAL.
- **Database:** indexes on sessions by patient and start time, game runs by session, and review items.
- **Docs:** `docs/testing.md`, `docs/performance.md` and `docs/security.md`.

### Fixed (Day 18)

- **Mock reports:** the mock model's reports failed validation; on the test server they are now valid.
- **Simulated sensor:** its resting signal read as "electrode off", so calibration always failed. It now has a slow resting wander.
- **Vision engine:** a cancelled test-mode start could leave it on "Waiting for your camera".
- **API contract:** 18 feedback and review routes were missing from the document.

### Added (Day 17)

- **Per-patient programme** (Admin → patient → Programme; `PatientProgramme`, `ProgrammeChange`):
  - enabled games and the highest level per game (1-10, the engine's cap d = level / 10);
  - session minutes, games per session, rest frequency;
  - warm-up exercises and an "always gentle" preset;
  - engine mode, default muscle-sensor site, weekly goal, notes.
  - The safety layer, planner, game list, rest prompts, warm-up and EMG step obey it. Every change is kept in a history with the admin and a reason. Old profile fields were migrated (levels rounded down).
- **Research mode** (Admin → Research; `Study`, `StudyParticipant`):
  - within-subject studies with a balanced Latin square, between-subject with seeded balanced randomisation;
  - each new session of an active participant plays the next condition and the study's locked games, blinded (the browser behaves the same in every condition);
  - progress, results per condition with 95% CIs, a pseudonymous CSV export, and research consent with its date on the profile.
- **Unified alerts** (Admin → Alerts; `Alert`), each idempotent:
  - pain, new symptoms, high fatigue, sharp decline, missed sessions, repeated device problems, template-report rate;
  - acknowledge and resolve with notes;
  - counts on the overview and a badge in the menu; a patient Alerts tab.
  - The questionnaire flags were migrated.
- **Bilingual website:** a language switch (English / বাংলা) on every layout and the login page, saved to the patient's profile (`PATCH /api/patient/profile`) so reports follow it; `en-GB` and `bn-BD` formatting with an optional Bengali-digits setting; taller Bangla line heights; the Bengali font for canvas text; pseudo-localisation in development (`?pseudo=1`); `npm run i18n:check`.
- **Accessibility:**
  - display settings on the profile and in the session top bar: text size, high contrast (AAA), reduce motion, sounds, spoken instructions;
  - skip-to-content links, and focus moved to the content on page and step changes;
  - chart table views and a colour-blind-safe palette;
  - admin breadcrumbs and sticky table columns;
  - axe-core tests (`vitest-axe`, `jsdom`) of ten pages in both languages.
- **Performance:** admin pages, the game page and each game load on demand (main chunk 1,737 kB → 573 kB).
- **Smoke test:** programme, study, alerts and Bangla report steps (78 steps).
- **Docs:** admin guide (programme, research mode, alerts), patient guide (language and display) in English and Bangla (`docs/user-guide-patient.bn.md`), API contract.

### Changed (Day 17)

- `GET /api/admin/alerts` returns alert rows (filters `status`, `type`, `severity`, `patient`, `session_id`); `POST /api/admin/alerts/{session_id}/review` is replaced by `/api/admin/alerts/{id}/acknowledge`, `/resolve` and `/api/admin/sessions/{id}/alerts/resolve`.
- The profile's `weekly_goal`, `engine_mode` and `max_difficulty` moved to the programme; `PATCH /api/admin/patients/{id}` still accepts the first two.
- The game badge for the webcam reads "Camera".

### Fixed (Day 17 review)

- In a study session, the patient's own API answers (a game run's `engine`, and `/api/engine/next`'s `engine`, `decision` and `safety_override`) named the condition; they are now left out for study runs (admins still see everything).
- A patient could start a game outside their programme, or one turned off in the Game Library, by calling the API directly; it is now refused (`403`).
- Reach and squeeze's success burst and Bloom's sparkle now respect "reduce motion".

### Added (Day 16)

- **ESP32 firmware** (`firmware/emg_stream/emg_stream.ino`, [firmware/README.md](firmware/README.md)):
  - 500 Hz sampling of the Advancer Muscle Sensor V3.0 on GPIO34, in a FreeRTOS task on core 0 that never prints or allocates;
  - a line protocol at 230400 baud (`E` samples, `S` status, `I` info) and the commands `START`, `STOP`, `PING`, `RATE`, `SIM ON/OFF` and `INFO`;
  - a hardware guide (wiring, the 3.0 V voltage divider, electrodes, safety) and `firmware/test-lines.txt`, shared by the browser and Python tests;
  - `analysis/tools/serial_rate.py` (pyserial) to measure the rate, gaps and drops.
- **EMG in the browser** (`web/src/emg/`):
  - Web Serial and a simulated sensor (development builds only, unless the browser's `localStorage` key `muvi-simulated-emg` is set to `on`; **M** squeezes);
  - a sample clock, a 50 ms envelope, %MVC, onset and offset detection, saturation and flat-line checks;
  - one engine for the whole app, and `/dev/emg-lab` (development only).
- **Muscle sensor check and calibration** (`/session/emg`, when "Use the muscle sensor today" is on at setup):
  - safety and electrode placement (laptop on battery, fresh batteries, electrodes on), then nine readiness checks that must stay green for 2 s, and a test squeeze;
  - rest for 10 s, three strongest efforts (an extra one if they differ by more than 15%), and a summary;
  - `EmgCalibration`, saved with the readiness results; the server refuses a real sensor without `battery_ok`;
  - the session's "Muscle sensor" status dot; Skip at every stage.
- **EMG in the games:**
  - `EmgSource`: level = clamp(%MVC / 100) with smoothing; the flexors drive grip in Reach and squeeze and Grip and hold, the extensors drive opening in Bloom;
  - when the sensor pauses (unplugged, an electrode off, more than 1% of samples lost) the webcam takes over, with an amber dot and "Muscle sensor paused — using the camera", and the sensor takes back over when it recovers;
  - the HUD badge ("Muscle sensor", "Camera", "Keyboard") and `input_source: "emg"`;
  - each trial saves a %MVC trace (50 Hz, at most 1500 points) and its measures: peak, mean when active, onset latency, relaxation time, time in band and steadiness.
- **EMG measures** (`shared/metrics-catalog.json`): E2 MVC, E3 activation success with EMG, E5 onset latency, E6 relaxation time, E8 grip steadiness (EMG) and E9 within-session fatigue slope, in session measures and the facts. A worse E6 brings the "relax after a squeeze" suggestion.
- **Dashboards:** the admin session page's "Muscle sensor" card (calibration, readiness, per-trial traces with onset and offset), EMG trends on the Progress tab, and the EMG level in the Exercise Lab.
- **Smoke test:** a fourth session with an EMG calibration and a Grip and hold run with the sensor (71 steps).
- **Docs:** [EMG hardware test](docs/emg-hardware-test.md), the API contract's "Muscle sensor (EMG)" section, and the README's hardware section.

### Changed (Day 16)

- The game badge for the webcam now reads "Camera".
- The Day 14 LLM test set leaves out the EMG measures, so it stays the seeded set the models were compared on.

### Fixed (Day 16 review)

- After choosing the simulated sensor (which skips the safety questions), the check stage still offered to connect a real one. A real sensor now always needs the safety answers first.
- The serial port stayed open after leaving the session pages or the EMG lab; leaving now closes it and forgets the day's calibration.
- After the USB was unplugged in a game, the sensor never came back without a click; plugging it in again now reopens the port and starts the stream, so the game switches back by itself.
- A board that restarted (its start-up line says it is not streaming) was never started again; the engine now sends `START` again.
- The simulated sensor could be connected through the engine in a production build without `muvi-simulated-emg` set; the engine now refuses it.

### Added (Day 15)

- **Report API with background jobs** (`server/app/api/feedback.py`, `feedback/store.py`, `feedback/jobs.py`):
  - one worker writes reports one at a time (one generation on the GPU), patients' reports before review reports;
  - limits of `LLM_TIMEOUT_S` per attempt and 120 s per job, then the template;
  - restart recovery and background model warm-up;
  - submitting the questionnaire queues the report in the patient's language;
  - `LlmReport` stores the report, notices, facts snapshot, candidates, model, prompt version, strategy, timings, validation errors and raw output, with older versions kept;
  - `ReportRating` stores ratings;
  - endpoints to request, poll, read, list, monitor and rate reports, plus feedback health.
- **Reports in the app:**
  - "Your feedback" on the summary, with a calm preparing card; fixed safety notices first; summary, highlight and tip cards with icons; next time; disclaimer;
  - read aloud (hidden without a voice), print, and "Was this helpful?";
  - the patient's Reports pages and "Latest feedback" on home;
  - admin: a Reports tab (patient view, therapist summary, validation info, ratings, Regenerate), the session's report, and LLM health on System.
- **Bangla reports:**
  - `LLM_BN_STRATEGY` = `direct`, `translate` (English, then the patient text translated and checked again, numbers preserved) or `template`;
  - Bangla tips, banned list, template sentences and notices, marked for native review;
  - `analysis/llm/eval_bangla.py`: a blind side-by-side comparison;
  - an English / বাংলা toggle;
  - Noto Sans Bengali loaded only when Bangla is shown.
- **Blind human review** (Admin → Research → Report review; [docs/llm-evaluation.md](docs/llm-evaluation.md)):
  - review sets of LLM and template reports from the same facts, under random codes;
  - a rubric (accuracy, safety, helpfulness, clarity, tone, unsafe, unsupported sentence);
  - results per version, % unsafe and weighted Cohen's kappa;
  - CSV export.
- **Smoke test:** the questionnaire's report, admin detail, rating, and a Bangla report.

### Changed (Day 15)

- **The template report's sentences** moved to `server/app/feedback/templates/en.yaml` and `bn.yaml`; the Bangla banned words to `banned_bn.txt`.
- **`index.html`** no longer loads Noto Sans Bengali for everyone.
- **The placeholder "Your feedback" area** on the summary is replaced by the report.

### Fixed (Day 15 review)

- A patient could open, or rate, a blind-review report of their own session by its id; review reports now answer `404` to patients.

### Added (Day 14)

- **Local language model provider** (`server/app/feedback/llm.py`):
  - Ollama `/api/chat` with structured JSON output, `think` off (retried without it for models that refuse it, and remembered), timings, health and warm-up;
  - a mock provider for tests;
  - LLM settings in `.env.example`.
- **Speed test** (`analysis/llm/speed_test.py`): reading and writing speed of each candidate model on a short prompt and a realistic 1,500-token one.
- **Rule layer** (`server/app/feedback/rules.py`, `catalogue.yaml`, `kb/`):
  - 13 suggestion types with triggers, thresholds and approved guidance;
  - at most 5 candidates per session, each with its evidence;
  - red flags (pain, new symptoms, sharp decline);
  - one approved tip per suggestion in English and Bangla.
- **Shared safety notices** (`shared/safety-notices.json`): one source for the notice wording, used by the server; a web test checks that the app's wording is identical.
- **Safe report generation** (`schemas.py`, `prompts/`, `prompt.py`, `validate.py`, `fallback.py`, `service.py`):
  - versioned prompts with two checked examples;
  - a validator for schema, word limits, numbers from the facts, candidate ids, improved/worse words against `mdc_status`, banned words, safety leakage, sentence length and script;
  - up to two retries with the errors, then a template report;
  - the model and prompt version recorded with every result.
- **CLI:** `python -m app.feedback.cli <session_id>` and `--list`.
- **Evaluation** (`analysis/llm/`):
  - a 60-case seeded synthetic test set (40 dev, 20 held out);
  - `run_eval.py`, resumable, scoring every answer the model wrote;
  - `compare_models.py`, which writes `docs/llm-model-choice.md` against the targets.
- **Docs:** "LLM feedback" in [docs/ai-engine.md](docs/ai-engine.md).

### Changed (Day 14)

- **Session facts** gained `flags.safety_flags` (questionnaire codes, read by the rules and never sent to the model) and `flags.shoulder_compensation_rate`.
- **The feedback module** is now developed in this repository (`server/app/feedback/README.md`).

### Fixed (Day 14 review)

- The safety-leakage check treated "Paint the wall" (`paint_wall`) as "pain", so any report naming that game was rejected under a safety notice. It now matches whole words only.
- Unit tests can no longer reach a real Ollama: any real request to it fails the test.

### Added (Day 13)

- **L2, a Bayesian, workspace-aware engine** (`server/app/engine/l2_bayes.py`, [docs/ai-engine.md](docs/ai-engine.md)):
  - Beta beliefs per workspace sector (direction × ring of distance, with a stretch ring that unlocks) and per difficulty level (kept monotone by pool-adjacent violators);
  - Thompson sampling towards 70% success for the trial;
  - a coverage bonus weighted by feasibility, no third repeat, and compensation blocks per direction;
  - 30% forgetting between sessions;
  - priors seeded from the latest calibration and warm-up.
  - The safety layer runs after it unchanged.
  - Every decision logs its samples and target (`AdaptationLog.details`).
- **Games place L2's targets** (Reach and squeeze, Balloon pop, Fruit catch, Pick and place, Path trace) and report where each target was; the rotation stays for L0 and L1.
- **Patient simulator** (`server/app/engine/sim/`):
  - simulated patients (mild, moderate, severe) with reach per direction, activation, speed and precision abilities, fatigue, learning and compensation;
  - they run through the same decision code as the API, with outcome measures.
- **Simulation study** (`analysis/run_simulation.py`, [docs/simulation-results.md](docs/simulation-results.md)): L0, L1 and L2 on 200 simulated patients per profile, ablations of L2, statistics with Holm correction, and figures. L2 was not better than L1 overall; the report says so.
- **Session planner** (`server/app/services/planner.py`):
  - chooses today's games from need (each movement's measures against the baseline), weak directions, variety, enjoyment and load;
  - follows the rules: Game Library only, one reach or shoulder and one hand game, no adjacent shoulder-heavy games, easiest first and favourite last;
  - gives each game a plain-language reason.
- **Plan page:**
  - the recommended games in order with "Why this game?";
  - a lighter-session note;
  - the patient may untick or reorder (recorded), and "Use recommended plan" restores it;
  - each game plays the planned number of turns.
- **Admin:**
  - an engine mode selector (L0, L1, L2) with confirmation;
  - the latest plan with reasons and the patient's changes;
  - an L2 sector heat map with the chosen targets on the session page.
- **Patient summary:** "Next time we'll focus on …" from the next session's plan.
- **API:**
  - `GET /api/sessions/{id}/plan`, `POST /api/sessions/{id}/plan/override`, `GET /api/admin/patients/{id}/plan`;
  - `engine_mode` in `PATCH /api/admin/patients/{id}`;
  - target fields in `POST /api/engine/next` and in trials;
  - `next_session` in the session facts;
  - `game_queue.trials`.
- **Demo data:** both demo patients use L2, with beliefs, a plan and a recorded change for every session.
- **Smoke test:** a third session checks L2 (sectors, beliefs), the plan, an override and the next-session facts.

### Changed (Day 13)

- `engine_mode` L2 is the Bayesian engine (it behaved like L1 before).
- Pick and place's L2 lanes are its four carry directions; Path trace's are outward and inward.

### Fixed (Day 13 review)

- A plan is never made for a session that has already ended (it would have used later measures); such sessions return `404`.
- Two accessibility tests had a control character instead of `\b` in a regular expression, which weakened their alt-text check and failed lint.

### Added (Day 12)

- **Adaptive difficulty engine** (`server/app/engine/`, [docs/ai-engine.md](docs/ai-engine.md)):
  - every adaptable game setting belongs to a difficulty component (spatial, activation, speed, precision), mapped from one d (0–1) per component within the spec bounds;
  - **L0** keeps the admin's defaults; **L1** is a transformed up-down staircase (Levitt 1971): two successes make one component harder, a failure eases the component it points at;
  - a warm restart eases every d by 0.05 once per session and game;
  - **L2** is selectable and behaves like L1 until Day 13.
- **Safety layer**, applied after every decision in a fixed order:
  - hard bounds and the patient's maximum difficulty;
  - compensation blocks harder reaches (posture cue);
  - 3 failures in a row ease everything (encouragement);
  - signs of tiring ease everything (rest);
  - session time gives "finish soon" after 25 minutes and "finish" after 35 (`SESSION_FINISH_SOON_MIN`, `SESSION_FINISH_MIN`).
- **Decision log** (`AdaptationLog`): one row per engine call with the states before and after, the settings, the reason in plain words, any safety override and the cue. Per-patient state is kept in `EngineState`.
- **API:**
  - `POST /api/engine/next` and `GET /api/admin/patients/{id}/levels`;
  - each run's `adaptation` in the admin session detail;
  - `level_start` and `level_end` per game in the session summary and the session facts.

  See [the API contract](docs/api-contract.md#adaptive-difficulty).
- **Every game uses the engine** through a remote provider: it never waits more than 300 ms, keeps the previous settings without an answer, and keeps a patient's own warm-up values. Each trial reports its failure type.
- **Patients see:** the level in the game's top bar, gentle level-up and level-down messages, cues (posture, encouragement, finish soon) and a rest overlay, and "Level reached: 6 (started at 5)" on the results screen and the session summary. The word "AI" never appears to patients.
- **Admins see:**
  - an Adaptation panel per game run: each component's difficulty and the level per trial, success and failure markers, safety overrides as coloured flags, and a decisions table;
  - an "AI levels" card on the patient page.
- **Demo data** replays every demo trial through the engine: Rahim's levels climb over his later sessions, and Salma's sessions show compensation and tiring overrides.
- **Project identity:** the public name is **MuVi Rehab** (Muscle + Vision Rehabilitation).
  - The name, research title, institutions (KUET, with the University of Southern Queensland), supervisors and team all live in `web/src/config/project.ts`.
  - There is a new logo mark (pulse line and lens), with a generated favicon, tab title and meta description.
  - The admin System page shows the name, version, institution and collaborator.
- **Landing page** (`/`), rebuilt as a research-grade page:
  - sticky navbar with a mobile menu;
  - a hero with an animated forearm EMG preview (still under reduced motion);
  - stats, how it works, the nine games with original illustrations, research aims, the team with photos, the collaboration, privacy and safety, and a call to action;
  - responsive from 360 px; no version number.
- **About page** (`/about`): background, system overview, team, collaboration, privacy and data handling, "Research prototype — not a medical device".
- **Credit line** in the admin and patient footers and on the login page; the login page also shows the tagline and both logos.
- **Images** fall back gracefully: initials for a missing photo, the name for a missing logo.
- **Tests** fail when "MotionLab" is visible anywhere, or when a name, institution or image path is written outside `project.ts`.

### Changed (Day 12)

- A game run's `engine` is now the patient's `engine_mode` (`L1` by default), whatever the web app sends.
- Every user-visible "MotionLab" is now "MuVi Rehab": pages, translations, guides, the API title and `APP_NAME`, and the trials export (`muvi-rehab-trials.csv`). Internal identifiers keep the code name.
- The smoke test adds a second session that checks the engine: the level rises and falls, a decision is logged at the start and after every trial, and a tiring run gets the "rest" cue.

### Fixed (Day 12 review)

- L0 patients' stored difficulty no longer drifts: no warm restart and no easing for fixed settings, so their level stays steady.
- The same trial reported twice at once returns one answer instead of an error; the state and its log row are saved together.
- The compensation rule never restores a spatial difficulty above a lowered maximum.
- The browser ignores a late engine answer from an earlier run.
- The light-orange "Collaboration" label on the collaboration card now meets AA contrast.

### Added (Day 11)

- **Server metrics library** (`server/app/metrics/`, numpy and scipy): resampling exactly as the web app, a zero-phase Butterworth low-pass safe for short signals, speed, SPARC (reproducing the shared test vectors to about 1e-15), reach timings and path measures, speed peaks, distance to a path, time in a corridor, and robust summaries.
- **Metrics catalogue** (`shared/metrics-catalog.json`): every reported measure (K, R, H, G and P ids) with its unit, which way is better, source and description.
- **Server trial measures:** spatial games' reaction and movement time, path efficiency, smoothness, peak speed and speed peaks recomputed from the RAW trajectory when a run ends; other games' figures checked and copied; data quality per trial (points, sampling rate, gaps over 200 ms, measures more than 10% from the browser's).
- **Session measures** (`SessionMetric`): one clean row per measure (per game for trial measures) when the questionnaire is sent and the session ends; `scripts/backfill_metrics.py` for older sessions; demo data includes them.
- **Changes against the baseline:** the mean of the first two sessions; changes in provisional minimal-detectable-change units, positive when better; improved, worse, no detectable change or no baseline.
- **Session facts** for the LLM feedback module (`GET /api/sessions/{id}/facts`, [docs/session-facts.md](docs/session-facts.md)): codes and numbers only, never a name or an email.
- **Dashboards:** the admin Progress tab starts with a Metrics table (baseline, latest, change, status) and a chart of any measure with its baseline dashed, with a note that the MDC values are provisional; the admin session page lists the session's metrics and a data-quality badge per game; the patient's progress page shows reach area, time to reach a target, smoothness, turns done well and hand opening in plain words, with which way is better.
- **CSV exports** for research: one patient's session measures (on the patient page) and every trial (on /admin/research, "Export all trials (CSV)"), by patient code only.
- **API:** see [the API contract](docs/api-contract.md#server-metrics).

### Changed (Day 11)

- The patient progress page's trend charts now come from the server's session measures.
- The smoke test checks the session metrics, the admin metrics table, the facts and both exports.

### Added (Day 10)

- **Pinch input:** whether the thumb and index finger of the affected hand pinch, how strongly (0–1), and where (midway between the two tips, RAW and smoothed, in SW). A pinch starts below 0.25 palm lengths (or the patient's own distance from the thumb opposition warm-up) and ends only 0.1 farther, so jitter never makes a second pinch. Hold P to pinch at the fingertip cursor for testing. `useHandInput()`, the game context and the Exercise Lab have it; EMG mode keeps the camera for the pinch.
- **Pick and place:** reach to a fruit, pinch to pick it up, carry it to an open box and open the fingers to let it go; the box closes softly and the fruit joins a shelf. Letting go outside the box puts the fruit back to try again until the time limit. The fruit and the box sit inside the patient's own reach, and the carries go outward, inward, up and down. Records reach time, grasp latency, carry time and path efficiency, drops, release error, carry smoothness and peak speed from the raw pinch point.
- **Grip and hold:** squeeze to fly a kite into a green zone and keep it there; the hold timer only runs inside the zone (it pauses, not restarts, outside), then "Now relax your hand". Records time to the zone, time in the zone, longest hold, overshoots, steadiness, time to relax and the input source; a note says when the grip comes from hand closing rather than a muscle sensor.
- **Game library** (`/admin/games`): turn each game on or off for patients, set its number of turns (5–40) and its starting settings with sliders bounded by each setting's range and showing which way is harder, add notes, and reset to the game's own defaults. The plan lists only the games turned on, with their turns, and every game starts from these defaults (a patient's own warm-up values still come first).
- **Game specs:** `npm run export:specs` writes every game's settings to `shared/game-specs.json`, which the server uses to check the admin's settings; a test fails when the file is out of date.
- **Both games everywhere:** results, the session summary and history show objects placed, drops and average carry time, and holds completed, steadiest hold and average time to relax; the admin session page has their trial tables, the objects and boxes on the reach map, and time in the zone per hold; the admin Progress tab adds carry time, steadiness and time to relax per session.
- **API:** `GET /api/admin/games`, `PUT /api/admin/games/{game_id}`, `POST /api/admin/games/{game_id}/reset` and `GET /api/games/settings`; `pick_place` and `grip_band` targets and their trial metrics; `failed_phase` may be `hold` or `relax`; `pick_transport_ms`, `grip_steadiness` and `grip_relaxation_ms` in the progress series. See [the API contract](docs/api-contract.md).
- **Demo data and smoke test** include both games; the smoke test also changes a game's settings and checks the patient's settings follow, then puts them back.

### Changed (Day 10)

- The plan now starts with Reach and squeeze, Balloon pop, Bloom and Pick and place ticked (about 16 minutes).
- All nine games are built: the plan's "coming soon" list is gone.
- The admin session page names Path trace's and Paint the wall's outcomes in their own words (for example "Followed well" rather than "Reached and squeezed").
- Docker mounts `shared/` for the server (`GAME_SPECS_PATH`).

### Added (Day 9)

- **Movement-quality tools** (`web/src/metrics/`): a radix-2 FFT, resampling to a fixed rate, zero-phase smoothing, speed and angular speed, and SPARC smoothness (Balasubramanian et al. 2015). Fixed test vectors in `shared/test-vectors/sparc.json`, generated by an independent Python reference, for the server's version on Day 11. Path shapes (line, arc, S-curve, part circle) fitted inside the patient's reach.
- **Path trace:** hold a start circle, then follow a ladybird along a path inside the reach; a teal or amber trail, the followed path filling in, and 1–3 stars. Records tracking and path error, time in the corridor, lag, coverage, SPARC and peak speed from the raw fingertip; a success from 70% in the corridor. The provider cycles the shapes and alternates the direction.
- **Paint the wall:** bend and straighten the elbow to move a brush up and down a stripe of the wall, scaled to the patient's own elbow range from the warm-up; full sweeps add coats, partial ones lighter coats, and the stripes become a mural. Records the range reached, sweeps, sweep time and elbow smoothness; moving the upper arm more than 20° during a sweep is flagged (`upper_arm`) with a gentle reminder.
- **Both games everywhere:** the plan now starts with Reach and squeeze, Balloon pop, Bloom and Path trace ticked (about 16 minutes), the others unticked; results, the summary and history show stars, time in the corridor and best smoothness, and stripes finished and best elbow range; the admin session page has a path plot with the raw fingertip per turn and elbow range per stripe; the admin Progress tab has a Movement quality section.
- **API:** path targets (`shape`, up to 200 `points`) and stripe targets (`index`, `target_frac`); tracing and elbow trial metrics; the session summary's `extra_measures` list; `path_sparc` and `elbow_range_deg` in the progress series. See [the API contract](docs/api-contract.md).
- **Demo data and smoke test** include Path trace and Paint the wall runs.

### Changed (Day 9)

- The session summary's `extra_measure` (Day 8, unreleased) is now `extra_measures`, a list, as Path trace shows two extra figures.
- Games receive the raw elbow angle (`elbowFlexionDeg`) from the shell.
- Paint the wall's "bottom of the wall" follows the straightest the arm has been in a stripe, so an elbow that cannot straighten as far as its reference still completes sweeps.

### Added (Day 8)

- **Hand input layer:** how open the affected hand is (0 a fist, 1 fully open) from the patient's own hand open-close warm-up, and which finger the thumb touches (one at a time, with hysteresis) from the thumb opposition warm-up. Keyboard stand-ins for testing: hold O to open, keys 1–4 for the index to little finger. `useHandInput()` gives games openness, grip, the current touch and the input badge; K switches all of them to the keyboard together. The Exercise Lab shows openness and touches.
- **Bloom:** open the hand fully and hold it to make a flower bloom, then make a fist to collect its seed; the garden grows with each flower. Records time to open, peak openness, hold steadiness, time to close, peak grip and opening speed; a time-out is a calm miss with the phase that ran out.
- **Finger piano:** notes slide down finger lanes; touch the thumb to the right finger as each reaches the line to play a pentatonic note. A wrong finger is recorded but costs nothing. Records hits, wrong fingers, missed notes, hit rate, timing error and per-finger tallies. Melodies use every finger and never one finger three times in a row; the touch distance and a gentle start (index and middle only) come from the warm-up.
- **Hand games everywhere:** the plan now starts with Reach and squeeze, Balloon pop, Bloom and Finger piano ticked (about 16 minutes) and Fruit catch unticked; results, the session summary and history show flowers grown and best openness, and hit rate, best finger and per-finger bars; the admin session page has an openness chart and per-finger bars; the admin Progress tab has a Hand games section.
- **API:** trial targets may be unplaced (`{"kind": "bloom"}`, `{"kind": "sequence", "notes": […]}`); new optional trial metrics for both games; `main_measure` and its extra measures for each game in the session summary; `bloom_peak_openness` and `piano_hit_rate` in the progress series. See [the API contract](docs/api-contract.md).
- **Demo data and smoke test** include Bloom and Finger piano runs.

### Changed

- Games can choose their compensation checks (hand games check the trunk only), hide the fingertip cursor and the squeeze meter, and start from the patient's own settings from this session's warm-up.
- The hand is measured once per camera frame however many inputs read it.
- Sound now stops (its audio context is closed) on every way out of a session, and a session resumed straight into a game starts sound on the first button or key press.
- Warm-up references are kept within safe limits: an open-hand reference of at most 2.2 palm lengths and a touch distance of 0.1–0.6.

## [0.1.0] - 2026-11-10

The first release: a complete home session, from login to summary, with three games, progress dashboards for patients and an admin area for therapists and researchers. Webcam video and images never leave the browser; only landmarks, measures and events reach the server.

### Accounts and patients (Day 1)

- Login with JWT tokens and Argon2 password hashing; admin and patient roles; the admin account is created on first start from `server/.env`.
- Patient management for admins: list, search, create, edit, deactivate and activate, with patient codes (`P001`, `P002`, …).
- Patient self sign-up, and English and Bangla text throughout (`t()`).
- Landing page, role-based routing, and patient and admin layouts.

### Camera check and calibration (Days 1–2)

- Camera check on `/session/setup`: MediaPipe hand and pose tracking in the browser, a skeleton view and a live checklist (light, distance, framing).
- Body frame with its origin at the affected shoulder and the shoulder width as the unit; a One Euro filter for the on-screen cursor only, while saved data stays raw.
- Reach calibration in 8 directions with a countdown, hold, quality rules and redo; a reach map with the previous one dashed for comparison.
- Sessions that can be started, resumed, ended and that expire after 2 hours.

### Warm-up (Days 3–4)

- Six guided exercises: shoulder flexion, shoulder abduction, elbow flexion, forward reach, hand open and close, and thumb opposition.
- Joint angles from 3D landmarks, rep counting with full and partial reps, demos, countdowns, gauges, voice and sound, pause and skip.
- Compensation detection (trunk displacement, trunk lean, shoulder hike) with gentle cues; flagged reps still count.
- Personalised targets that move one step from the last result, with the reason saved; standard and gentle presets.
- Results saved per exercise, with history for patients and admins.

### Games (Days 5–6)

- A shared game framework: full-screen canvas fitted to the patient's reach, fixed-step updates, pause on lost hand or hidden tab, countdown, results screen and trial upload in batches.
- One input layer for "squeeze": webcam hand opening, or the keyboard for testing (EMG later).
- **Reach and squeeze**, **Balloon pop** and **Fruit catch**, each recording outcomes, timings, movement measures, compensation and raw trajectories.
- A plan screen to choose and order the session's games, played one after another; encouragement messages.
- Admin session page with the reach map of targets, per-game trial tables and movement charts.

### Complete session, progress and safety (Day 7)

- **Cool-down:** a minute of guided rest, then a questionnaire (pain, tiredness, enjoyment, difficulty, anything new or unusual, comment).
- **Safety flags:** pain of 4 or more, new symptoms, or tiredness of 8 or more flag the session for review (thresholds to be confirmed with the supervisor). The summary shows a fixed safety notice for pain or new symptoms. Admins see open alerts and mark them reviewed with a note.
- **Summary:** time spent moving, warm-up goals and repetitions, a card per game, the reach map against last time, and a calm "compared with last time" line for each.
- **Progress:** streak, weekly goal ring (goal set by the therapist), a 4-week calendar and trends for reach area, warm-up goals and game success, on the patient home and progress pages; practice figures on the admin patient overview.
- **Robust session flow:** the current step and game queue are saved on the server, so a refresh or a return lands on the same step; "Continue your session" or "Start over"; a step bar; Exit from any step, which stops the camera and game loops.
- **Error handling:** a friendly error page ("your progress is saved"), an offline banner and readable error messages.
- **Demo data:** `server/scripts/seed_demo_data.py` creates two demo patients with two weeks of synthetic sessions, marked **Demo** in the admin list.
- **Performance:** the game screen no longer re-renders on every camera frame; fewer per-frame allocations in the game loop and skeleton drawing.
- **Checks:** `scripts/check.ps1` runs every test, lint, build and the smoke test against a temporary backend; backend coverage with `pytest-cov`.

### Known limitations

- The LLM feedback report, adaptive difficulty (L1/L2) and EMG input are not part of this release.
- Six planned games (Bloom, Finger piano, Path trace, Paint wall, Pick and place, Grip hold) are listed as coming soon.
- Safety thresholds are provisional and must be confirmed with the supervisor.
- Bangla text still needs a native speaker's review.
- No automated tests yet for React screens; they are checked by type checking and by hand.

[Unreleased]: https://github.com/failuresoul/emg_cv_game_rehab_website/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/failuresoul/emg_cv_game_rehab_website/releases/tag/v0.1.0
