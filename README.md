# The Six Lost Scrolls

**Nalanda Edition R8 · An offline Windows adventure**

**[R8 Windows release · The-Six-Lost-Scrolls-R8.exe](https://github.com/VptrCipher/Six_Lost_Scrolls/releases/tag/nalanda-r8-windows-exe)** · [Watch the game walkthrough](https://drive.google.com/file/d/11Hu76KFg3SOQEjVPGtlwEGr85rZy8xF5/view?usp=drive_link)

**Running locally is recommended.** The game uses real-time controls and audio cues, and the bundled runtime lets gameplay and Chotu’s AI guidance work offline after setup. For the R8 features described below, follow the [R8 Windows setup](#run-r8-on-windows).

**What do you leave behind for the next keeper?** Meera travels through six regions of India to recover six scrolls and rescue her grandfather. In Meghalaya, the person beside you inherits the living bridge you started, the care you deferred and the note you left. They decide whether to follow it. Chotu, a local AI guide powered by Intel OpenVINO GenAI, can help either player practise a specific idea before they act.

[Download R8 for Windows](https://github.com/VptrCipher/Six_Lost_Scrolls/archive/refs/heads/main.zip) · [Explore the AI Experience](#explore-ai-experience) · [See how the code fits together](#how-the-code-fits-together) · [Diagnostics and testing](#diagnostics-and-testing)

![Meera running toward the Last Library in Nalanda](docs/R6/pursuit.jpg)

## R8 features

| Feature | What you can do | Where to find it |
| --- | --- | --- |
| **Six-region campaign** | Solve regional puzzles, earn scroll powers, face the Collector and reach the Last Library. | **Play game** in the launcher |
| **Local two-player handoff** | Inherit a bridge shaped by another player, weigh their advice and use what you learned on a fresh layout. | **F6 → Two keepers · Pass the bridge** |
| **Offline AI guidance** | Ask Chotu a question about the puzzle and compare a locally ranked exercise with fixed guidance. | **Ask Chotu → Intel AI**, then **F8** inside practice |
| **Heritage Passport** | Explore cultural sources, play six guided workshops, try six unassisted challenges and answer recall questions. | **F7 → Heritage Passport** |
| **Local session reports** | Review practice, first-attempt outcomes and recall. Export a JSON file for the offline report viewer. | **Session report → Evidence** |

## Run R8 on Windows

**Single-file option.** Download the Windows executable from the [R8 release](https://github.com/VptrCipher/Six_Lost_Scrolls/releases/tag/nalanda-r8-windows-exe) and double-click it. The first launch extracts the game files automatically.

**Requirements** — Windows 10 or 11 x64, WebGL 2, .NET Framework 4.x and about 5 GB free for setup. The complete GitHub download is approximately 0.95 GB.

1. Use [Download R8 for Windows](https://github.com/VptrCipher/Six_Lost_Scrolls/archive/refs/heads/main.zip) or **Code → Download ZIP**.
2. Extract the entire download to a short writable path such as `C:\Games`. Open the extracted folder that contains this README.
3. Double-click [START GAME.cmd](START%20GAME.cmd). It assembles all nine package parts, verifies the assembled ZIP with SHA-256 and extracts the portable launcher. Leave the setup window open until it finishes.
4. Choose **Explore AI Experience** for the interactive tour or **Play game** for the campaign. Later launches can use `Six Lost Scrolls\Launchpad.exe` directly. If setup fails, see [Quick recovery](#quick-recovery).

The first download contains the Electron runtime, the game assets, the OpenVINO runtime and the model. After extraction, the game and Chotu can run offline without Node.js, Git LFS, an API key or a separate model download. The launcher is unsigned. Keep the `Game` folder beside `Launchpad.exe` when moving the portable build to another laptop. Campaign and tour progress are stored separately on the machine.

## Explore AI Experience

Start in **Explore AI Experience**. On a laptop with media keys, use **Fn** with the function keys if needed. **F6** opens stops, **F7** opens the Heritage Passport, and **F8** opens the AI inspector or the decision trace inside practice.

| Activity | How to play | What the game shows |
| --- | --- | --- |
| **Hampi melody** | In **Hampi**, press **R**, wait for the final flash and enter **1, 2, 3**. Compare **Standard** and **Intel AI**. In **Ask Chotu**, try **Which animal?** and **What order?** on the same attempt. Press **F8** in practice. | The first melody is **1, 3, 2**. The rules detect the same mistake in both modes. The trace shows what the model received, what it selected and which exercise is playing. **Switch exercise** gives the decision back to the player. |
| **Meghalaya bridge** | **F6 → Two keepers · Pass the bridge → Orchard**. Ask about a root that stopped growing and a bridge that already reaches across. Then choose **Span 2 → Guide → Let time pass**. Mark **Span 1**, choose **Tend here** and **Pass the bridge**. | Compare guidance about a missing path with guidance about upkeep without changing the board. The next keeper sees the current bridge and your advice. |
| **Inherited crossing** | Hand over the keyboard. The next keeper can choose **Span 1 → Tend** or try their own response. Open **Try another without help**, then visit **F7 → Session report → Evidence**. | The second player has a meaningful choice. The report distinguishes practice, first-attempt transfer and immediate recall. |
| **Nalanda chase** | **F6 → Nalanda → Enter**. Move left or right, jump with **Up** or **Space**, and slide with **Down**. | The Last Run takes 60 seconds with a 64-second standard deadline. A collision costs 1.5 seconds and some lead. |

### The Bridge You Leave Behind

Choose **Orchard** to guide a gap or **School** to work on a route that needs care. The first keeper has two turns to guide, tend or let time pass, then leaves one marked instruction. The second keeper inherits the existing segments and has three turns to respond. A misleading note can stay on the board while the new keeper chooses a better action. You can share one keyboard, play both roles yourself or rewind the inherited turn to try a different decision.

On the same board, ask **“Why did the new root stop growing?”** and **“Why care for a bridge that already reaches across?”** Compare **Trace the tip** with **Return next season**. One exercise highlights guidance for new growth. The other focuses on returning to care for an existing span. Read the live result in the trace and try the other exercise if you want to compare. The inherited board remains available when you return from practice.

![Inherited bridge board with a keeper's note on one span](docs/R5/inherited.jpg)

*Earlier workshop capture showing the inherited board and note.*

The workshop takes inspiration from living-root bridges in the Khasi and Jaintia Hills of Meghalaya, where communities guide the aerial roots of *Ficus elastica* over time. R8 compresses years into turns and uses fictional care symbols and board rules. The activity introduces the idea of ongoing care, while the Passport’s sources give learners a way to explore the practice in context. [Ludwig et al., Scientific Reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC6706416/)

## The adventure beyond the tour

The full campaign gives each region a distinct interaction and a scroll power. The Heritage Passport also has six guided workshops, six fresh challenges and an immediate recall question for each region.

| Region | What you practise | Scroll power |
| --- | --- | --- |
| **Hampi** | Identify resonating pillars and remember the melody | Echo Strike |
| **Dholavira** | Route water and manage receiving capacity | Water Walker |
| **Alappuzha** | Balance rowing rhythm, effort and the caller’s cue | Kalari Arts |
| **Meghalaya** | Guide new growth and care for an inherited crossing | Root Call |
| **Abhaneri** | Read stair connections and stop at the right water level | Puppet Strings |
| **Konark** | Align a marker using the direction of a shadow | Sunbeam |

Open **Dadu’s Atlas** with **M**, then **P** for powers and rewards. The title-screen **Collector duel** shortcut lets you inspect the fight directly. In the duel, **V** shows the move guide, **Q** opens the scroll wheel and **E** casts a matching power. Using six distinct scrolls in one phase restores stamina and clears cooldowns once. The concluding pursuit tests timing and movement. **Esc** pauses or skips a cinematic when one is playing. **F11** toggles fullscreen. [Campaign and controls guide](docs/START%20HERE.txt)

## How Chotu uses Intel OpenVINO

1. **The game detects the situation.** Puzzle rules identify the action and its outcome. The activity supplies two authored teaching cues and can include a short player question or a preset focus.
2. **A local worker ranks the two cues.** Intel OpenVINO GenAI’s `TextRerankPipeline` runs a bundled INT8 build of `cross-encoder/ms-marco-TinyBERT-L-2-v2`. The model is pretrained and fixed during play. It scores the relevance of the prepared options.
3. **The game opens the chosen exercise.** The trace shows the model’s choice and the exercise currently playing. The player can switch lessons. Puzzle rules continue to determine valid moves, completion, rewards and the independent challenge.
4. **The experience continues with fixed guidance when needed.** **Standard** is the rule-based comparison mode. Fixed help remains available if the model cannot complete a request. Successful results report the worker used for inference.

The Electron desktop layer passes requests between the game and a separate inference worker. Device selection evaluates compatible targets and may use CPU, eligible integrated graphics or NPU according to what is available and passes warm-up checks. Read the worker on a successful call to identify the device used on that laptop. Rendering and inference are reported separately. [Game integration](NalandaSource/build.cjs) · [Desktop worker broker](base/desktop/chotu.cjs) · [Ranking code](chotu/rank.cjs) · [Model manifest and licence](original/production/chotu/model/manifest.json)

## How the code fits together

| Layer | Code path |
| --- | --- |
| **Launcher and desktop shell** | The WinForms [launcher](NalandaSource/Launchpad.cs) starts the packaged Electron game with the campaign or tour profile. Electron’s [main process](base/desktop/main.cjs) loads the local game and handles inference and report export requests from the [preload bridge](base/desktop/preload.cjs). |
| **Game and R8 integration** | [original/src/game.ts](original/src/game.ts) is the earlier TypeScript adventure entry point. R8 uses its packaged baseline in [base/](base/). The [R8 builder](NalandaSource/build.cjs) reads the baseline’s archive layout, checks the expected integration points, adds the R8 modules and cinematics, and writes `Nalanda Edition/resources/app.asar`. |
| **Puzzle state and display** | [field-rules.js](NalandaSource/field-rules.js) creates boards and determines the next state from a player action. [field.js](NalandaSource/field.js) renders those states and controls the workshop UI. [coach.js](NalandaSource/coach.js) connects exercises, local inference and session reporting. |
| **Local inference** | The [desktop broker](base/desktop/chotu.cjs) starts device workers. [rank.cjs](chotu/rank.cjs) builds a query and a pair of candidates, calls OpenVINO and returns the selected variant, worker device and rerank time. [lessons.json](chotu/lessons.json) holds authored prompts and lesson descriptions. |
| **Campaign navigation and finale** | [atlas.js](NalandaSource/atlas.js) implements the atlas and power interface, [cinema.js](NalandaSource/cinema.js) plays the story films, and [runner.js](NalandaSource/runner.js) and [pursuit.js](NalandaSource/pursuit.js) implement the final chase. |

## Diagnostics and testing

### Inspect AI decisions and export a session

- **Check one decision.** Use **F8 inside practice** to inspect the situation, candidate selection, current exercise, reported worker and inference timing.
- **Check repeatability.** Use **F8 outside practice → Test local AI** for 20 practice calls. For a longer comparison, use **Compare 60 questions**. This runs each authored question with both candidate orders.
- **Export a play session.** Open **Session report → Evidence → Save evidence**. Open the report viewer HTML file beside `Launchpad.exe` in a browser and select **Open session JSON**. The viewer reads the file locally and includes a printable classroom activity. Exports can include the processor name and gameplay results. Custom question text stays out of the export. [Sample session from R6](docs/R6/scripted-session.json)

### Archived R8 development comparison

These results come from an OpenVINO development run on an **AMD Ryzen 7 9700X CPU**. Use the in-game inspector for results from your own machine. [Archived R8 results](docs/R8-Demo-Playbook.md#19-what-were-the-results)

| Measurement | Archived result |
| --- | ---: |
| Move-only rule matched the expected cue | 30 / 60 (50%) |
| TinyBERT matched the expected cue | 54 / 60 (90%) |
| Keyword rules matched the expected cue | 59 / 60 (98.3%) |
| Selection changed after reversing candidate order | 0 / 60 |
| Incomplete candidate pairs | 0 / 60 |
| Median first-order rerank time | 1.26 ms |
| 95th-percentile first-order rerank time | 2.35 ms |

The keyword baseline scored highest on this authored set. Its rules and questions were developed together, so the comparison measures cue matching on these particular examples. The reverse pass measures selection stability. Timings measure the rerank call and exclude startup, rendering and the full time a player waits for a visible response. [Question fixture](QA/questions.json) · [Evaluation code](QA/evaluate.js)

### What the regression checks cover

| Check | Inspectable evidence |
| --- | --- |
| Bridge rules | The test enumerates **54 reachable handoffs** and checks that each can be solved in at most three inheritor turns. It also checks rewind, note retention and the six guided and six transfer boards. [Rule test](QA/field-rules.cjs) |
| Packaged learning flow | The desktop test exercises real model calls, all 12 activities, both bridge routes, changing guidance on the same board and local export. [Tour test](QA/field-desktop.cjs) |
| Campaign, powers and films | Automated routes drive the six-region campaign. Targeted checks cover distinct power use, the cinematic player, skip controls and recovery. [Campaign replay](QA/campaign/play.cjs) · [Power checks](QA/powers.cjs) · [Film checks](QA/films.cjs) |
| Local evidence viewer | The desk test checks report import, invalid input, layout and the printable lesson. [Desk test](QA/desk.cjs) |

### Practice and transfer

The session report tracks which exercise a player chose, how they handled a new board on their first unassisted attempt, and their immediate recall answers. These are separate observations. They can help a player identify a concept to revisit or give a teacher a starting point for a discussion about growth and care. Long-term learning gains still need a separate study.

## Package verification and source

The [releases directory](releases/) contains `R8.part01` through `R8.part09`. Setup joins them in numeric order and checks the **assembled portable ZIP** before extraction. The expected SHA-256 is in the [checksum file](releases/The-Six-Lost-Scrolls-Nalanda-Windows-x64-R8.zip.sha256).

```text
700A1D59067F015A61FFB6CD286362FAA57E47524D9A1EF67BE1689C86CBF3CE
```

For a developer rebuild on Windows, use a clean checkout, Node.js 22 or 24, Windows PowerShell and the .NET Framework compiler. The first command prepares the bundled runtime. The build script then rebuilds the game archive, compiles the launcher and copies the local runtime into the portable folder.

```powershell
& '.\START GAME.cmd' --prepare
Copy-Item -Recurse -LiteralPath '.\Six Lost Scrolls\Game' -Destination '.\Nalanda Edition'
& '.\Build Windows.cmd'
```

Use `npm install` to install the root test dependency. `npm run test:powers` checks the powers and `npm run test:campaign` drives the packaged game. Run `npm run test:field` before `npm run test:desk` so the desk test can open a generated session. Use `npx playwright-core install chromium` for the browser-based checks.

| Repository area | What it contains |
| --- | --- |
| [NalandaSource](NalandaSource/) | R8 integration, workshops, campaign overlays, cinematics, finale and Windows launcher |
| [base](base/) and [original](original/) | Packaged game baseline and the earlier editable TypeScript project |
| [chotu](chotu/) and [QA](QA/) | Local ranking worker, authored lessons, test fixtures and verification scripts |
| [Cinematics/Game](Cinematics/Game/) | The eight in-game WebM files |
| [docs](docs/) | Player instructions, local report viewer and archived development notes |

Project code is covered by the [project licence](LICENSE). Bundled model and third-party dependencies carry their own licence notices.

### Quick recovery

- **Setup fails or the checksum differs.** Open the `releases` folder next to `START GAME.cmd` and check for `R8.part01` through `R8.part09`. If a part is missing or verification still fails, download the complete GitHub ZIP, extract it into a new writable folder such as `C:\Games\SixLostScrolls-R8`, and run `START GAME.cmd` from there.
- **No tour controls appear.** Return to the launcher and choose **Explore AI Experience**. Try **Fn + F6/F7/F8** on laptops with media keys.
- **The AI worker is still starting.** Wait in the tour and check **F8** again. Use **Standard** for fixed guidance while the worker starts.
- **The report viewer needs a file.** Select the JSON saved from **Evidence**. Use the copy beside `Launchpad.exe` for local review and printing.
