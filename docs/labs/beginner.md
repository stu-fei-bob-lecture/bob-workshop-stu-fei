# STU FEI — Beginner Track

Five labs · ~120 minutes total · No prior Bob experience needed

---

## Track Overview

| # | Lab | Time | Goal |
|---|---|---|---|
| B1 | **Explore Modes & Build the STU FEI Welcome App** | 25 min | Learn the three Bob modes by building a confetti welcome page |
| B2 | **Build the STU FEI Quiz: Learn to Write Good Prompts** | 25 min | Learn to write clear prompts and improve an app in small steps — no installs needed |
| B3 | **Build a Study Chart with npm: Your First Project with Packages** | 25 min | Install a ready-made library with npm and run a local project with Vite |
| B4 | **Connect & Expand Galaxium Travels: Flights with Layovers** | 25 min | Add a real feature to a full-stack app using Ask → Plan → Agent |
| B5 | **Date Picker, Price Ranker & Booking Agent** | 20 min | Three quick enhancements showing Bob handling UI, logic, and mock AI |

!!! tip "How to use this guide"
    Labs B1–B3 are a bit simpler, B4–B5 a bit more advanced. You can go through them in order, or pick the ones you feel most comfortable with. If a lab seems too easy, feel free to skip it. Every prompt block is copy-pasteable — click the copy icon on the top-right of any code block.

---

## Prerequisites

- [ ] **IBM Bob IDE** installed and signed in — download from [bob.ibm.com/download](https://bob.ibm.com/download)

---

## Lab B1 — Explore Modes & Build the STU FEI Welcome App

**25 minutes** · No code experience needed

### What you will learn

The three Bob modes — **Ask**, **Plan**, and **Agent** — each have a distinct role. This lab makes the difference tangible by using all three to build a single small app.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Ask mode\nLearn the modes"] --> P["📋 Plan mode\nDesign the app"] --> G["⚙️ Agent mode\nBuild it"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,P,G node
```

### Why use three modes instead of just one?

Splitting work across modes is a **smart development pattern**, not just a Bob quirk. Each mode has different tool permissions by design:

- **Ask** can read files but cannot write or run commands — safe for exploration and Q&A
- **Plan** can read files and write documentation (e.g. `.md` plan files), but cannot run shell commands — ideal for design without side-effects
- **Agent** can read, write, and run commands — the full power of an autonomous coding agent

Using the right mode for each phase keeps Bob's actions **predictable, reviewable, and reversible**. When you prototype in Ask, nothing breaks. When you finalize in Agent, every action is intentional.

### Step 1 — Ask mode: understand the modes

1. Create a new empty folder on your computer (e.g. `stu-fei-welcome`)
2. Launch **IBM Bob**, then open that folder as your project (**File → Open Folder…**, select the folder)

    !!! info "Do you see \"Restricted Mode\" or a question about trusting the authors of the files?"
        After you open the folder, Bob may show a bar at the top saying **Restricted Mode is intended for safe code browsing. Trust this folder to enable all features.**, or a dialog asking whether you trust the authors of the files. Some features are disabled in Restricted Mode, so unlock the folder:

        - in the dialog, select **Yes, I trust the authors**
        - or click **Manage** in the top bar, then click **Trust** in the **Workspace Trust** window (or press `⌘` + `Enter`)

        This is your own folder that you have just created, so you can trust it. Only trust folders whose origin you know.

3. The Bob chat is usually open right after launch — it is the panel on the right side of the window with the message input field at the bottom. If you do not see it, click the Bob icon beside the navigation bar, or use the shortcut `Option + Command + B` (macOS) / `Ctrl + Alt + B` (Windows, Linux).
4. Select **Ask** mode — the mode selector is on the **+** button below the message input field. You can also switch modes with the shortcut `⌘` + `.` (macOS) or `Ctrl` + `.` (Windows, Linux).
5. Send this prompt:

    ```
    What are the three built-in Bob modes, what tools does each one permit,
    and when should I use each?
    ```

**Observe:** Bob gives a clear answer but cannot create files or run commands.
Ask mode is read-only by design — perfect for questions and exploration.

!!! info "Ask mode = read-only"
    Ask mode has no `edit` or `command` tool groups. Bob can see your code but cannot touch it. This is the safest mode to use when you want answers without the risk of unintended changes.

### Step 2 — Plan mode: design the app

1. Switch to **Plan** mode using the **+** button below the message input field
2. Send this prompt:

    ```
    Plan a simple web page called "STU FEI Welcome", built as a single file index.html.
    It should show a full-screen welcome page with:
    - Background colour IBM Bob blue (#0f62fe)
    - White text: "Welcome to STU FEI"
    - Subtitle: "Powered by IBM Bob"
    - A confetti burst when the page loads

    The confetti must use only CSS keyframe animations and a few lines of plain JavaScript —
    no libraries, no installs. Everything stays in this one file. Produce a list of the page parts, the CSS animation approach, and how the file will be organised.
    ```

3. If Bob asks for permission (for example to write the plan to a file), click **Approve** to approve the change

**Observe:** Bob produces a detailed plan — page parts, CSS strategy, file structure — but writes nothing to disk. Plan mode can design but not implement.

!!! info "Plan mode = design without side-effects"
    Plan mode can read files and write documentation (like plan notes or `.md` files), but cannot execute shell commands or modify source code. Use it to pair-design with Bob before committing to an implementation. A good plan prompt saves you from costly mid-build pivots.

!!! tip "Why plan before building?"
    Asking Bob to plan first gives you a chance to review and refine the approach. If the plan looks off, you correct it here — not after Bob has written 15 files. This is the same discipline as writing a design doc before opening an editor.

### Step 3 — Agent mode: implement

1. Switch to **Agent** mode
2. Send this prompt:

    ```
    Implement the plan you just designed.
    Create a single file index.html with the IBM Bob blue colour scheme,
    the welcome text, and the confetti: about 40 randomly coloured and
    positioned <span> elements animated with CSS keyframes, created by a few
    lines of plain JavaScript. No libraries, no installs.
    ```

3. Bob asks for permission to create the file — click **Approve** to approve the change

**Observe:**

- Bob creates one file, `index.html`, in your folder
- It contains the welcome layout, the confetti CSS animation, and a few lines of JavaScript that generate ~40 `<span>` elements with random colours, positions, rotation, and staggered animation delays

!!! tip "Manual approval or auto-approve for edits?"
    Bob will ask permission before creating files or running commands. You can choose how to handle it:

    **Manual approval** (default) — you click **Approve** before every action.

    - ✅ You see exactly what Bob does and learn from it
    - ✅ You can edit or reject a proposed action before it runs
    - ❌ It is slower — you wait and click for every edit

    **Auto-approve for edits** — in Bob's settings, turn on auto-approve for **Edit files**.

    - ✅ Bob creates and edits files smoothly, without waiting for your click
    - ❌ You have less control over changes, which can lead to unexpected edits and data loss if you have no backup or version control (e.g. Git)

### Step 4 — Run it

In the file list (the **Explorer** panel on the left side of the Bob window, showing the files of the open folder; open it with the files icon at the top of the side bar), right-click `index.html` and choose **Open in Integrated Browser** — the page opens right inside Bob, and confetti should burst on load. Refresh the page with the refresh button (↻) at the top of the browser to see it again.

!!! tip "Prefer your own browser?"
    Right-click `index.html`, choose **Copy Path**, and paste the path as a link into your browser's address bar (e.g. `file:///path/to/index.html`).

!!! tip "Didn't get confetti?"
    Ask Bob in Agent mode: `"The confetti isn't appearing — check index.html and that the CSS animation names match."`

    **This is normal iterative development.** First runs rarely work perfectly. Bob reads the error, diagnoses it, and fixes it — often in one message. The pattern is: run → observe → feed the error back → repeat.

### Step 5 — Reflection: start a new task

Switch back to **Ask** mode, click the **+ New task** button at the top of the chat to start a fresh conversation, and send:

```
What would have happened if I had asked you to create or edit
a file in Ask mode instead of Agent mode?
```

!!! info "Why start a new task?"
    Bob has a **270,000-token context window** — a large but finite budget. Every file read, tool call, and response consumes tokens. Starting a new task with **+ New task** gives you a clean slate for a new topic. The old conversation stays in history but no longer consumes your budget.

    **Best practice:** Start a new task when you change topic, finish a build phase, or notice Bob starting to drift or contradict itself. Keep tasks focused and short.

---

## Lab B2 — Build the STU FEI Quiz: Learn to Write Good Prompts

**25 minutes** · No code experience needed

### What you will learn

In Lab B1 you learned **which mode to use**. In this lab you learn **how to talk to Bob**. You will build a small quiz web page — a single file you open by double-clicking it — and discover that the quality of the result depends mostly on the quality of your prompt.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Ask mode\nLearn the prompt recipe"] --> G["⚙️ Agent mode\nBuild the quiz"] --> I["🔁 Agent mode\nImprove it in small steps"] --> E["🔍 Ask mode\nUnderstand what Bob wrote"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,G,I,E node
```

### Why does the prompt matter so much?

Bob cannot read your mind. If you write *"make a quiz"*, Bob has to guess the topic, the number of questions, the look, and the technology — and every guess may be wrong. A good prompt answers four simple questions:

| Part | Question it answers | Example |
|---|---|---|
| **Goal** | What do I want? | A quiz web page |
| **Content** | What should be inside? | 5 questions about Bob modes, 3 answers each |
| **Look** | How should it look? | Blue background `#0f62fe`, white text, big buttons |
| **Limits** | What must Bob *not* do? | One file only, no libraries, no internet needed |

### Step 1 — Ask mode: learn the recipe

1. Create a new empty folder on your computer (e.g. `stu-fei-quiz`)
2. Open it in **IBM Bob** (**File → Open Folder…**). If Restricted Mode appears, click **Trust** (see Lab B1, Step 1)
3. In the Bob chat (the panel on the right side of the window with the message input field), select **Ask** mode using the **+** button below that field, and send:

```
I have never programmed. Explain in simple words what makes a good prompt
for an AI coding assistant. Give me a short recipe I can reuse,
with one example for a web page.
```

**Observe:** Bob explains the idea in plain language and writes nothing to disk — Ask mode is read-only.

### Step 2 — Agent mode: build the quiz

1. Switch to **Agent** mode
2. Send this prompt — notice that it contains all four parts of the recipe:

```
Create a quiz web page in a single file called index.html.

Content: 5 multiple-choice questions about IBM Bob, based on what I just
learned (the Ask, Plan and Agent modes and what each one can do).
Each question has 3 answers and exactly one is correct.
Show one question at a time and a "Next" button.
At the end, show the score, for example "You got 4 out of 5".

Look: full-screen, background colour #0f62fe, white text, large rounded
answer buttons, a centred layout that also works on a phone.

Limits: everything (HTML, CSS and JavaScript) in this one file.
No external libraries and no internet connection needed.
```

**Observe:**

- Bob creates one file, `index.html`
- It contains the questions, the styling, and the small piece of logic that counts your score
- Bob may ask permission to create the file — **read the request, then click Approve**

!!! tip "One file, zero setup"
    Because the prompt said *single file, no libraries*, there is nothing to install. This is a good example of a **limit** making your life easier — without it, Bob might have scaffolded a full project with `npm`.

### Step 3 — Open it in the browser

In the file list (the **Explorer** panel on the left side of the Bob window), right-click `index.html` and choose **Open in Integrated Browser**. Play through the quiz. To use your own browser instead, choose **Copy Path** and paste the path as a link into the address bar (e.g. `file:///path/to/index.html`).

!!! tip "Something doesn't work?"
    Do not panic and do not try to fix the code yourself. Describe what you see, in plain words, back to Bob in Agent mode, for example:
    `"When I click an answer nothing happens. Please fix it."`
    The pattern is the same as in Lab B1: **run → observe → tell Bob → repeat**.

### Step 4 — Improve it in small steps

Send each of the three prompts below separately, then refresh the page with the refresh button (↻) at the top of the browser and check the result before sending the next one.

**Improvement 1 — instant feedback:**

```
When I click an answer, colour it green if it is correct and red if it is wrong,
and also highlight the correct answer in green. Disable the other buttons
until I click "Next".
```

**Improvement 2 — progress bar:**

```
Add a thin white progress bar at the top of the page that fills up
as I move through the questions. Show "Question 2 of 5" above the question.
```

**Improvement 3 — restart:**

```
On the final screen, add a "Try again" button that restarts the quiz
and shuffles the order of the questions.
```

!!! info "Why one change at a time?"
    If you ask for ten things in one prompt and something breaks, you will not know which change caused it — and neither will Bob. Small steps are easy to check, easy to correct, and easy to undo. If you do not like a result, simply tell Bob: `"Undo the last change."`

### Step 5 — Ask mode: understand what Bob wrote

Switch to **Ask** mode, click **+ New task**, and send:

```
Open @index.html. Explain to me, as if I have never programmed,
what the three parts of this file do: the HTML, the CSS and the JavaScript.
Then show me where the list of questions is stored and how I could
add a sixth question myself.
```

**Observe:** Bob walks you through the file in plain language. You now know where to change a question — and you can do it by hand, without Bob.

!!! tip "Use `@file` to point Bob at a file"
    Typing `@` followed by a file name gives Bob the exact file to read. It is faster and more precise than describing the file yourself.

### Step 6 — Make it yours (bonus, 5 min)

In **Agent** mode, start another **+ New task** and use the recipe to design your own change. For example:

```
Add 3 more questions about studying at FEI STU that I will write myself.
Put them at the end of the question list, with placeholder text
that I can replace.
```

Or change the topic of the whole quiz, the colours, or the title. Use all four parts of the recipe: **Goal, Content, Look, Limits**.

---


## Lab B3 — Build a Study Chart with npm: Your First Project with Packages

**25 minutes** · No code experience needed

### What you will learn

In Labs B1 and B2 you built pages in a single file. Real projects almost always use **ready-made packages** written by other developers — and a tool called **npm** manages them. In this lab you build a small app, "STU FEI Study Hours": you enter how many hours you studied on each day of the week, and a bar chart updates instantly. You will not draw the chart yourself — you will install the **Chart.js** library with npm.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Ask mode\nWhat is npm?"] --> P["📋 Plan mode\nDesign the app"] --> G["⚙️ Agent mode\nBuild it and install a package"] --> R["▶️ Terminal\nRun it"] --> E["🔍 Ask mode\nSee what was installed"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,P,G,R,E node
```

### Glossary: what is npm?

| Term | In simple words |
|---|---|
| **Node.js** | A program that can run JavaScript outside the browser. Both npm and Vite need it. |
| **npm** | An "app store" for code: one command downloads a ready-made package (e.g. Chart.js) into your project. |
| **`package.json`** | The list of packages the project uses, plus the commands to run it. |
| **`node_modules/`** | The folder where npm downloads packages. It is often large and is never edited by hand. |
| **Vite** | A tool that sets up the project and runs a local test server (`npm run dev`). |

### Prerequisites

- [ ] Node.js 20 LTS installed — check it with `node --version` in a terminal (see [Setup (Príprava)](../setup.md#4-other-prerequisites))

### Step 1 — Ask mode: understand npm

1. Create a new empty folder on your computer (e.g. `stu-fei-study-chart`)
2. Open it in **IBM Bob** (**File → Open Folder…**). If Restricted Mode appears, click **Trust** (see Lab B1, Step 1)
3. In the Bob chat (the panel on the right side of the window with the message input field), select **Ask** mode using the **+** button below that field, and send:

```
I have never programmed. Explain in simple words what npm is,
what the package.json file and the node_modules folder are for,
and what the Vite tool does. Use one everyday comparison.
```

**Observe:** Bob explains the terms in plain language and writes nothing to disk.

### Step 2 — Plan mode: design the app

Switch to **Plan** mode and send:

```
Plan a small web app "STU FEI Study Hours" using Vite
(plain JavaScript, no React) and the npm package Chart.js.

The user enters hours studied for each day of the week (Mon–Sun)
in seven number fields, and a bar chart updates instantly.
Colour of the bars and the heading: IBM Bob blue (#0f62fe).

Produce the file layout, the list of npm packages to install,
and the commands to run the app.
```

**Observe:** the plan names the `chart.js` package, the project files, and the `npm install` and `npm run dev` commands — nothing has been created or installed yet.

### Step 3 — Agent mode: build the project

1. Click **+ New task** and switch to **Agent** mode
2. Send this prompt:

```
Implement the "STU FEI Study Hours" plan.
Create a Vite project with plain JavaScript in the current folder,
install the chart.js package with npm, build seven number fields
(Mon–Sun) and a bar chart that updates as I type.
Use IBM Bob blue (#0f62fe).
Do not start the server yet — tell me the command to run when you are done.
```

**Observe:**

- Bob runs `npm create vite` and creates the project skeleton
- Bob runs `npm install chart.js` — a new entry appears in `package.json` and a `node_modules/` folder is created
- Bob creates the page, styles, and the code that draws the chart from the fields
- Bob asks permission before every command — **read the command** before clicking **Approve**. `npm` commands download code from the internet, so it is worth knowing what is being installed.

!!! tip "Why not turn on auto-approve for commands?"
    Auto-approving file edits is acceptable in a small project. But running commands and installing packages can change your computer, so approve them manually in this lab.

### Step 4 — Run it

1. Open the built-in terminal (**Terminal → New Terminal**) — it starts inside the project folder
2. Run:

```bash
npm run dev
```

3. The terminal prints a line like `Local: http://localhost:5173/`. Click it while holding `⌘` (macOS) or `Ctrl` (Windows, Linux), or copy it and paste it into the address bar of your browser. If port 5173 is busy, Vite prints a different number — use the one you see in the terminal.

Type hours into the fields — the chart should change instantly.

Keep the terminal open while you use the app. Stop the server with `Ctrl` + `C`.

!!! tip "Something doesn't work?"
    Copy the error text from the terminal and send it to Bob in Agent mode: `"Running npm run dev shows this error: …"`. If the terminal says `npm: command not found`, Node.js is not installed — go back to [Setup (Príprava)](../setup.md#4-other-prerequisites) and restart Bob after installing.

### Step 5 — Improve it with one change

The server can keep running — Vite refreshes the page by itself when a file is saved. In **Agent** mode, send:

```
Below the chart show the text "Total this week: X hours", where X is the sum
of all seven fields. If the sum is at least 20, add "Goal reached!" next to it.
```

Check that the total changes as you type. If it doesn't, describe to Bob what you see.

### Step 6 — Ask mode: see what was installed

Switch to **Ask** mode, click **+ New task**, and send:

```
Open @package.json. Explain to me, as if I have never programmed,
what the "dependencies" and "scripts" entries mean. Then tell me
why the node_modules folder is not uploaded to Git and how someone
else can recreate it on their own computer.
```

**Observe:** Bob explains that `package.json` is the "recipe" and `node_modules/` can be recreated at any time with `npm install` — which is why only the recipe is uploaded to Git.

!!! info "Why not write everything from scratch?"
    The Chart.js library represents thousands of hours of work by other developers. With npm you get it in one command. At the same time, every package is someone else's code — install only what you need, and prefer packages that are actively maintained.

---


## Lab B4 — Connect & Expand Galaxium Travels: Flights with Layovers

**25 minutes** · Requires Lab B1 complete

### What you will learn

Galaxium Travels is the official IBM Bob demo app — a full-stack interplanetary booking system. You will run `/init` to give Bob deep context, then plan and implement a real feature across the full stack.

### Why `/init` matters

Large language models are **stateless** — each new conversation starts with zero memory of the codebase. Without explicit context, Bob must re-discover every file from scratch on every task, which wastes tokens and produces inconsistent results.

`/init` solves this by scanning the project and writing a structured `AGENTS.md` summary that Bob reads at the start of every conversation automatically. It is the equivalent of onboarding documentation for Bob — written once, applied everywhere.

### Prerequisites

- [ ] Lab B1 complete (modes understood)
- [ ] Python 3.8+ installed
- [ ] Node.js 20 LTS installed
- [ ] Git installed and configured — see [Setup (Príprava)](../setup.md#4-other-prerequisites)
- [ ] Galaxium Travels repo available at `galaxium-travels/` (already included in the workshop repo — no separate clone needed)

### Step 1 — Open the project and start the app

1. Clone the workshop repo (skip if you already have it): [github.com/stu-fei-bob-lecture/bob-workshop-stu-fei](https://github.com/stu-fei-bob-lecture/bob-workshop-stu-fei)

    ```bash
    git clone --recurse-submodules https://github.com/stu-fei-bob-lecture/bob-workshop-stu-fei.git
    ```

    `galaxium-travels/` is a git submodule, so `--recurse-submodules` is required — without it the folder will be empty. If you already cloned without it, run `git submodule update --init` inside the repo.

2. In **IBM Bob**, open the `galaxium-travels/` folder from the cloned repo (`bob-workshop-stu-fei/galaxium-travels`) as your project (**File → Open Folder…**). If Restricted Mode appears, click **Trust** (see Lab B1, Step 1)
3. Open the built-in terminal (**Terminal → New Terminal**) — it starts inside `galaxium-travels/`
4. Run:

```bash
./start.sh
```

Keep this terminal open — it runs the servers. Use a second terminal for anything else.

Open `http://localhost:5173` — you should see the Galaxium flight booking UI.

!!! note "Start.sh takes ~2 minutes"
    It installs Python deps, Node deps, and starts both servers. Frontend on `:5173`, backend on `:8001`.

### Step 2 — Run `/init`

1. Make sure `bob-workshop-stu-fei/galaxium-travels` is still the folder open in **IBM Bob** (from Step 1)
2. Switch to **Agent** mode
3. Type `/init` and send

**What happens:** Bob reads the entire codebase, then writes:

- `AGENTS.md` at the repo root — project overview, key constraints, file map
- `.bob/rules-agent/AGENTS-agent.md` — Agent-mode-specific context (file structure, naming conventions)
- `.bob/rules-plan/AGENTS-plan.md` — Plan-mode-specific context (architecture, constraints)
- `.bob/rules-ask/AGENTS-ask.md` — Ask-mode-specific context (project overview, glossary)

If `AGENTS.md` already exists (e.g. from a previous `/init` run), Bob **overwrites** it with a fresh scan. Any manual additions you want to keep should be moved to a separate rules file in `.bob/rules/` before re-running.

**Read `AGENTS.md` together.** Bob has discovered:

- The three services (frontend / backend / hold service)
- Custom Tailwind tokens (`space-dark`, `space-blue`, `cosmic-purple`, …)
- The FastMCP integration at `/mcp`
- The key constraint: **every new backend endpoint needs a REST handler AND a matching MCP tool**

!!! info "AGENTS.md — Bob's memory across sessions"
    Bob automatically injects `AGENTS.md` into every new conversation. This means:

    - New team members get project context instantly when they `git clone` and open Bob
    - You never repeat the same "here's how this project works" prompt
    - Rules and constraints discovered in one session carry forward to the next

    **Re-run `/init` whenever you add new modules, change directory structure, or onboard new team members.**

!!! tip "You can edit AGENTS.md manually"
    The automated scan is a starting point. Add your own lines: deployment conventions, business rules, things the scan can't infer. Think of it as your team's living onboarding doc.

### Step 3 — Plan the layovers feature

Switch to **Plan** mode and send:

```
Plan a "flights with layovers" feature for Galaxium Travels.

A layover is a stop between the origin and final destination,
with a planet name and layover duration in minutes.

The feature needs:
1. A LayoverStop type added to the TypeScript types and Python models
2. FlightRoute updated to hold a list of layover stops (can be empty)
3. Price calculation that adds 10% per layover stop
4. An updated route card UI showing layover stops inline

Follow the existing AGENTS.md conventions.
```

**Observe:** Bob produces a plan across all three layers without writing a single file.

!!! tip "Always reference AGENTS.md conventions in your Plan prompts"
    Telling Bob to "follow the existing AGENTS.md conventions" is a powerful shorthand. Because AGENTS.md describes your project's patterns, Bob applies them automatically — naming conventions, file locations, required MCP tools alongside REST endpoints — without you having to repeat everything.

### Step 4 — Implement

Start a **+ New task** and switch to **Agent** mode before sending this prompt. This keeps implementation context clean and separate from the planning discussion:

```
Implement the layovers plan. Follow the AGENTS.md conventions:
- Add the REST endpoint AND a matching MCP tool for any new backend route
- Use snake_case in Python, PascalCase for TypeScript types
- Use the existing Tailwind space tokens for any new UI elements
```

**Observe Bob working across:**

- `booking_system_backend/models.py` — `LayoverStop` model
- `booking_system_backend/server.py` — updated route schema
- `booking_system_frontend/src/types/` — `LayoverStop` TypeScript type
- `booking_system_frontend/src/pages/Flights.tsx` — updated route card
- A new `LayoverBadge` component

!!! info "FastMCP and MCP tool registration"
    Galaxium Travels uses `FastMCP`, which **automatically exposes all FastAPI routes as MCP tools** — you don't need to manually register each one. The AGENTS.md constraint "REST + MCP tool" reflects this pattern: adding a REST endpoint is sufficient, and the MCP tool appears automatically. Bob may still generate an explicit `mcp.tool()` decorator; both approaches work, and the explicit form makes the tool's schema easier to customise later.

**Restart the backend, refresh the browser** — multi-stop routes now appear.

!!! info "Why start a new task for implementation?"
    Starting a fresh task before the Agent implementation run keeps the planning discussion out of the implementation context. This prevents the model from trying to reconcile half-finished plans with the real files it is writing — a common cause of drift. Clean context → focused results.

### Step 5 — Verify

In **Ask** mode:

```
Does the new layover implementation follow the AGENTS.md constraint
that every backend route has both a REST handler and an MCP tool?
```

This is **trust but verify** — a healthy habit with any agentic tool. Ask mode can audit the codebase without risk of accidentally changing anything.

---

## Lab B5 — Date Picker, Price Ranker & Booking Agent

**20 minutes** · Requires Lab B4 complete · App must be running

### What you will learn

Three quick enhancements showing Bob handling UI input, sorting logic, and a mock AI agent pattern — all without leaving the Galaxium codebase. Each enhancement shows a different Bob prompt technique.

### Enhancement 1 — Date picker (Agent mode)

```
Add a departure date picker to the Galaxium flight search form.
Use a native HTML <input type="date">.
When a date is selected, filter the search results client-side
to show only flights available on that day.
No external date library.
```

**Why this prompt works:** It is **specific** (native `<input type="date">`), states the **constraint** (no library), and describes the **expected behaviour** (filter on selection). Vague prompts like "add a date thing" produce inconsistent results. Be as specific as the input field on a well-designed form.

Verify the date input renders and the results list updates on selection.

### Enhancement 2 — Price sort toggle (Agent mode)

```
Add a sort toggle button to the Galaxium flight search results.
Clicking it cycles between "Price: Low to High" and "Price: High to Low".
Implement the sort entirely in component state — no external sort library.
```

Verify clicking the button re-orders the results.

!!! tip "Use `@path/to/file` to give Bob precise context"
    If Bob needs context from a specific file, use `@booking_system_frontend/src/pages/Flights.tsx` in your prompt instead of describing the file. Bob reads it directly. This is faster than pasting code and avoids copy-paste errors.

### Enhancement 3 — Interplanetary Booking Agent (Plan → Agent)

This enhancement follows the **Plan → new task → Agent** pattern deliberately — it is more complex and benefits from a design pass first.

First, switch to **Plan** mode:

```
Design a mock AI booking agent component called BookingAgent.
It takes a natural-language text input (e.g. "cheapest route to Europa")
and returns the top 3 matching routes from the existing flight data
using keyword matching and price/speed intent detection.
No real LLM call — pure client-side JavaScript logic.
```

Then click **+ New task**, switch to **Agent** mode:

```
Implement the BookingAgent component you just planned.
- A text input + submit button
- Parse the input for destination keywords and "cheapest"/"fastest" intent
- Filter and rank the flights array accordingly
- Display the top 3 matching routes as cards
```

**Test it:** type `"cheapest route to Europa"` — the top 3 cheapest Europa flights should appear.

!!! tip "Ask Bob to explain it"
    Switch to Ask mode: `"How does BookingAgent decide which flights match the intent 'cheapest'? Walk me through the logic."`

    **This is great habit.** Using Ask mode to review Agent's output helps you understand code Bob wrote — so you own it, not just run it.

---

## Key patterns from this track

| Pattern | Why it matters |
|---|---|
| **Ask → Plan → Agent** | Each phase has the right permissions. Design without side-effects, then implement with confidence. |
| **Start a + New task between phases** | Clean context = focused results. Prevents planning drift from contaminating implementation. |
| **Run `/init` first on any new project** | Gives Bob persistent context without re-reading files every session. |
| **Re-run `/init` after major changes** | Keeps AGENTS.md current as the project grows. |
| **Review before approving** | Read every proposed command before clicking Approve. Bob can edit commands too. |
| **Be specific in prompts** | Name the file, the function, the constraint. Vague prompts produce vague code. |
| **Use `@file/path` references** | Give Bob the exact file it needs rather than describing it. |

---

## What's next?

| If you want to go deeper… | Try |
|---|---|
| Team standards and SDLC automation | [Intermediate Track](intermediate.md) |
| Custom modes, MCP, and advanced Bob config | [Expert Track](expert.md) |
