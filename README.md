# ChristmasCohesionCHRISTMAS COHESION 2026 | MUSEUM QUEST
======================================
SOURCE: Christmas Game.zip, Outlook email Game, 18 Dec 2026. The ZIP contains
organiser-answer-key.csv (not XLSX). 64 distinct questions, 16 in each set,
4 easy/8 medium/4 hard per set, max 32 points per set. All 64 have hints.
7 question images and 65 hint images included with original filenames.

1. HOST THE GAME
- Extract this ZIP. In your GitHub ChristmasCohesion repository, upload the
  CONTENTS of the site folder (not the folder itself) to the publishing root.
- Settings > Pages: deploy from branch, main, /(root), if not already enabled.
- Open https://dstacsr.github.io/ChristmasCohesion/ on a phone.
- IMPORTANT: use one device and one browser per team. Refreshing resumes saved
  progress; a different device/private window/cleared storage will not resume.
  Start time is recorded on Start / resume quest, end when all 16 are solved.
- For test runs use a private browsing window and leave central tracking disabled.
  Clear the test browser's site data before the actual event.

2. PHOTOS
- Original paths: question-images/F2-Q24-1.jpg, F2-Q24-2.jpg, etc.
- hints/F2-Q11-1.jpg, hints/F2-Q11-2.jpg, etc.
- The game uses the known source filenames and also checks exact ID filenames
  (e.g. F2-Q02.jpg) in question-images/ or the site root, or hints/ for hints.
  JPG, JPEG, PNG, WEBP (upper/lowercase extensions) supported. Newly added
  numbered photos must be added to the corresponding images/hints array in
  questions.js. Missing images are hidden. Photos are tappable to enlarge.
- All hints for a question are displayed together; charge 5 min only once.

3. AUTOMATIC GITHUB RESULTS (optional setup, required for central collection)
GitHub Pages is static, so it cannot write back on its own. The included
Cloudflare Worker acts as the write endpoint, keeping the GitHub token private.
Use only if your organisation permits these services and public game content.
A. Create a separate PRIVATE GitHub repo, e.g. dstacsr/ChristmasCohesionResults.
   Initialise it with a README. Do not use the public website repo for results.
B. In GitHub Settings > Developer settings > Personal access tokens >
   Fine-grained tokens, generate a short-lived token restricted to that repo
   with repository Contents read/write permission. Copy it privately.
C. Create a Cloudflare Worker using the Cloudflare dashboard. Replace its
   module code with results-backend/worker.js. In Settings > Variables and
   Secrets add GITHUB_REPO (text: owner/repo), and GITHUB_TOKEN (secret: token).
   Deploy the Worker and copy its HTTPS URL. Do not upload worker.js to Pages.
D. Edit site/config.js (in the Pages repo), set RESULTS_ENDPOINT to your Worker
   URL. Commit it. Play a test completion on the real site and check that the
   private repo contains results/team-01.json. Remove the test result file and
   clear browser site data before the event. Do not use official teams for tests
   once the event starts. Revoke the token when results collection is over.
E. At completion the game sends automatically. A failed send displays a retry
   button; a JSON download is also available as a manual fallback. The Worker
   stores one completed result per team; retry of the same attempt is accepted.
   To correct a duplicate, organiser reviews and deletes the old result if needed.
F. To export: download the private repo ZIP, extract, run the included
   export_results.py with path/to/results as argument; leaderboard.csv opens in
   Excel and ranks by descending points, then lowest adjusted time (ties shared).
   Or inspect individual JSON files directly. Timestamps are UTC ISO format;
   game screen displays Singapore time.

4. LIMITATIONS / DECISIONS
- All questions must be answered correctly to complete, so every finisher has
  32 points; adjusted time determines the winner. No skip or early finish.
- Case, punctuation and spacing are ignored; explicit aliases and selected
  multi-part matching rules handle variants from marking notes. Free text is
  not AI graded; unexpected valid wording can still be rejected. Organiser
  should review acceptable answers in advance. Source answer key is not itself
  uploaded, but the browser needs its answers, so players can inspect them and
  manipulate their own local timer/score. This is a casual honour-system game,
  not tamper-proof. Worker checks consistency but cannot verify honest gameplay.
- Team number is not authentication; anyone could impersonate a team. Use a
  trusted team captain and verify disputed results. CORS is not authentication.
- Public Pages exposes photos and question data to anyone, including answer
  keys embedded in JS. Verify permissions and remove site after the event if
  needed. No personal names are collected. The backend is not deployed here;
  central tracking works only after the organiser configures and tests it.
