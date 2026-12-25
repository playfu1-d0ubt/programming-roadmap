# Stretch Tasks Main Phases: Progress
 
Tick a box when done, and note the date. `[x]` = done. Tasks tagged **(Round 4)** are the next small quick wins.
 
**Size key:** S = under an hour, M = a session, L = several sessions
 
List refreshed 25/12/26 (was 02/11/26). Refresh changes: Round 4 priority shortlist below at top; new projects since November added (DataTidy, video analysis tool, AO3 skin); LibreOffice check linked to the verified CLI-Anything harness. Project #14 (beginner Python lessons repo) is paused, not abandoned.

## Progress by round

- Round 1: safety checks (Discord Bot token check, Song Quiz passwords) - done
- Round 2: repo polish (`LICENSE`, README sections, topics and About, fresh clone test) - done
- Round 3: profile and portfolio (profile README, pinned repos, links, phone-size test, favicon and 404) - done
- Round 4: small quick wins inside each project - In progress

### Round 4 priority shortlist (do these first, S before M)

1. S: Ball Drop high score to file
2. S: Ball Drop pause key
3. S: Ball Drop gameplay GIF in README
4. S: Task Tracker `GET /tasks?done=true` filter
5. S: Task Tracker database path from environment variable
6. S: Task Tracker production server note (gunicorn/waitress) in README
7. M: `tests.yml` (pytest + ruff) for Task Tracker only — Heart-Rate, Line-Following, Prosthetic Hand done Nov 2026; Task Tracker waits for its tests
---
 
## Across every project
 
- [x] S: Add a `LICENSE` file (MIT) to each repo
- [x] S: Make sure each README has the same sections: what it does, how to run, limitations, what I learned
- [ ] S: Add a screenshot or short GIF to each README that lacks one
- [x] S: Add GitHub topics and an About description to every repo
- [x] S: Run `ruff check` on the six oldest repos and fix what it finds (newer repos should pass already)
- [ ] S: Add a `ruff check` step to the `tests.yml` workflow in Price Tracker and Song Quiz, so CI catches style problems as well as failing tests
- [ ] S: Update the action versions in each `tests.yml` to clear the Node.js warning (check each action's releases page for the current version first)
- [ ] M: Add a `tests.yml` (pytest and ruff) to Task Tracker, Heart-Rate Analyser, Line-Following and Prosthetic Hand, copied from Price Tracker (Heart-Rate done 02/11/26, Line-Following and Prosthetic Hand done 05/11/26. Task Tracker waits for its tests)**(Round 4)**
- [x] S: Check charts, GIFs and plots in Robot Arm IMU Analysis, Heart-Rate Analyser, Line-Following and Prosthetic Hand are readable in dark mode
- [ ] M: Add docstrings and type hints to the main functions in the six oldest repos (CSV Cleaner, Price Tracker and Discord Bot docstrings done 05/11/26, type hints not yet)
- [x] S: Check every README's "how to run" from a fresh clone
## CSV Cleaner
 
- [ ] M: Add `pytest` tests using small fake CSV files
- [x] S: Add a `--dry-run` option that reports what would change without writing anything (done 05/11/26)
- [ ] M: Print a summary of what was fixed (already shows rows in/out and duplicates; add rows changed)
- [ ] M: Handle different encodings and delimiters (semicolons, tabs)
- [ ] M: Accept `.xlsx` files as input as well as CSV
## Song Quiz
 
- [ ] M: Add `pytest` tests for the scoring and input-checking functions (partly done 02/11/26: `hint`, passwords, `read_lines`, `get_choice` and `leaderboard` are covered; the scoring in `quiz` and the checks in `new_login` are not)
- [ ] M: Pull the name, age and password checks out of `new_login` into small functions, then test them with the normal/boundary/erroneous table using `pytest.mark.parametrize`
- [ ] M: Pull the scoring out of `quiz` into its own function and test it
- [x] S: Check how passwords are stored. If they're plain text, hash them with `hashlib`
- [ ] M: Move the leaderboard and logins from plain text files to JSON
- [ ] M: Add difficulty levels or song categories
- [ ] M: Split the code into modules (game logic, file handling, menus)
## Price Tracker
 
- [x] M: Add `pytest` tests and a GitHub Actions workflow (done 02/11/26)
- [ ] M: Test `fetch_page` by replacing `requests.get` with a stand-in (`monkeypatch`), to cover the 404, timeout and connection error messages
- [ ] M: Chart the price history for a product with `matplotlib`
- [ ] M: Move the list of products and settings into a config file
- [x] S: Replace `print` with the `logging` module (done 05/11/26. Result lines stay `print`, `sys.exit` errors unchanged)
- [ ] M: Send a notification when a price drops (Discord webhook is free; email also works)
- [ ] M: Handle a page layout changing without crashing, and say what went wrong (already shows a clear message; check it covers every case)
- [x] S: Document the cron setup in the README
## Ball Drop
 
- [x] S: Save the high score to a file **(Round 4)** (done 25/12/26)
- [ ] M: Add sound effects and a mute key
- [x] S: Add a pause key **(Round 4)** (done 25/12/26)
- [ ] M: Add power-ups (slow-down, extra life)
- [ ] M: Refactor the player and ball into classes
- [x] S: Add a GIF of gameplay to the README **(Round 4)** (done 25/12/26)
## Python Practice (message bot, loops, dice game)
 
- [x] S: Add a short README section explaining each exercise
- [ ] M: Add tests for the small functions (encoder, dice rolls)
- [ ] M: Add roll statistics to the dice game (how often each number came up)
- [ ] S: Add a few new exercises that use things learned since (files, pandas, argparse)
## Discord Bot
 
- [ ] M: Add slash commands (`/help`) alongside the `!` commands
- [ ] M: Split commands into cogs
- [x] S: Add `logging` for errors and command usage (done 05/11/26)
- [ ] M: Write up how to keep it running for free (a `systemd` service on my own machine)
- [x] S: Check that no token or ID is anywhere in the git history
## GitHub profile README
 
- [x] S: Update the project table and skills each time a project finishes (done for now; repeat for each new project)
- [x] S: Pin the six most relevant repos
- [x] S: Check all links work and none point to deleted or renamed repos
## Portfolio website
 
- [ ] M: Add a preview image to each project card (screenshots were tried and removed, so find a design that suits)
- [ ] M: Run Lighthouse in Chrome and fix the accessibility and performance warnings
- [x] S: Test on a phone-sized window and fix anything that overflows
- [x] S: Add a favicon and a custom 404 page
- [ ] M: Add an About or Contact section
- [ ] L: Add tag filters to the project list with JavaScript
## Robot Arm IMU Analysis
 
- [ ] M: Compare IMU motion with the robot's own data (`robot-triangle-150.csv`): line up the clocks, then compare movement
- [ ] M: Find out why the spikes appear one after another along the arm (digitus, carpus, radius, humerus)
- [x] S: Confirm the gyroscope units in the dataset documentation and state them in the README **(Round 4)**
- [ ] M: Test whether the offsets stay the same on another recording
- [ ] M: Work out each segment's tilt from the accelerometer and gyroscope (a complementary filter)
- [ ] M: Add `pytest` tests for `magnitude` and `remove_offset`
- [ ] S: Add a Jupyter notebook version that walks through the findings
## Excel Report Generator
 
- [x] S: Add a totals row and conditional formatting (highlight the best month) (done 06/11/26. Totals on all three sheets, best row highlighted on all three)
- [x] S: Flag a partial final month in the report itself (done 06/11/26. Note column on the By month sheet)
- [ ] M: Add month-over-month change to the "By month" sheet
- [ ] M: Add `--from` and `--to` date options
- [ ] M: Let the column names be set in a config file or options
- [ ] S: Open the output in LibreOffice Calc (free) and note the result in the README (trial candidate: CLI-Anything `libreoffice` harness, verified 25/12/26 — media archive #26)
- [ ] S: Check whether the chart text is readable in dark mode
- [ ] M: Add `pytest` tests for `summarise` using a tiny hand-made DataFrame
## Task Tracker API
 
- [ ] M: Add `pytest` tests using Flask's test client, with a temporary database so tests don't touch `tasks.db`
- [ ] S: Add a filter to the list, like `GET /tasks?done=true` **(Round 4)**
- [ ] S: Let the database path be set with an environment variable instead of being fixed in `db.py` **(Round 4)**
- [ ] S: Run it with a production server (`gunicorn` or `waitress`) and note how in the README **(Round 4)**
- [ ] M: Add due dates to tasks, with validation for the date format
- [ ] M: Add a simple API key check, so not everyone who can reach the server can change tasks
More Task Tracker ideas are parked at the bottom of this file.
 
## Heart-Rate Signal Analyser
 
- [ ] M: Run it on a public heart recording (ECG or pulse) and note what breaks. Do not commit the file; link to where it came from in the README
- [ ] M: Add heart-rate variability (how much the gaps between beats vary)
- [ ] S: Add a `--no-show` option so it saves the graph without opening a window
- [ ] S: Add `--low` and `--high` options for the filter band
- [ ] M: Add a warning when a gap is much longer than the others (a missed beat)
## Line-Following Robot Simulator
 
- [ ] M: Add a PID controller (Phase 13) so the robot settles on the middle of the line, and plot it next to the simple rule
- [ ] M: Add tests for `Sensor.position` and for `plot_path` (check the file is written)
- [ ] M: Add a curved line, like a circle (`Line.contains` already takes x)
- [ ] S: Add random noise to the sensors and see if the robot still follows
- [ ] M: Animate the run with matplotlib and save a GIF for the README
## Prosthetic Hand Simulator
 
- [ ] M: Average the classifier comparison over several seeds, to check whether the 3 point gap at noise 1.0 is real
- [ ] M: Try other values of `k` for KNN and add a small table to the README
- [ ] M: Smooth the hand's twitch by taking the most common guess of the last 3 windows
- [ ] S: Add a `--noise` option to `demo.py` so the twitch can be seen at higher noise
- [ ] S: Make `demo.py` save the GIF only when asked (a `--save` option), so running it doesn't overwrite the committed one
- [ ] M: Add a fourth gesture, such as a pinch, with its own size and smoothness
- [ ] S: Add type hints to the main functions
## DataTidy (added at refresh 25/12/26)

Built Dec 2026 (side-hustle/homelab direction, local tool). Practice opportunities from the CSV/report skills since:

- [ ] M: Turn the fresh-extract pack checks into a real `pytest` suite with tiny fake CSVs (edge cases: empty file, apostrophes in names, mixed encodings/delimiters)
- [ ] S: Synthetic messy-data generator script, so test data is reproducible instead of hand-made files
- [ ] M: Hosted-readiness checklist only when hosting is real (UX laws + break-list from media archive #11/#12) — do not build hosted features early

## Video analysis tool (added at refresh 25/12/26)

`tiktok.py` in OpenCode config (Whisper transcripts + contact sheets), used Dec 2026 media dumps:

- [ ] S: Batch mode: process a whole folder of videos into one indexed output folder
- [ ] S: Warn when the Whisper model garbles proper nouns (flag low-confidence names for manual check)

## AO3 Skin (Fusion) (added at refresh 25/12/26)

CSS/skin project, desktop fixes done Dec 2026:

- [ ] S: Responsive check list (sidebar, text size, mobile buttons) kept as a repeatable test note after each change
- [ ] M: Document which snippets are load-bearing (do-not-edit list) in the repo README

## Parked for later
 
Ideas I'm keeping but not doing soon.
 
- [ ] M: Task Tracker: add pagination (`?limit=` and `?page=`) to `GET /tasks`
- [ ] M: Task Tracker: split `app.py` into a Flask blueprint once it grows
- [ ] M: Task Tracker: build a small web page (HTML and JavaScript `fetch`) that uses the API as its back end
- [ ] S: Task Tracker: add a `DELETE /tasks?done=true` endpoint that clears all finished tasks
- [ ] L: Task Tracker: add users, so each person has their own task list
 
