<p align="center"><b>risk2Safe · Safety up. Risk down.</b></p>

# SCTA Studio

A simple web app for human factors **Safety Critical Task Analysis (SCTA)** in oil, gas and energy facilities. It walks you through the seven-step SCTA process one screen at a time. At each decision point in the process flowchart it asks you a Yes / No question and tells you what to do next.

The home page opens with a short introduction to SCTA. It covers what SCTA is, why it is required, where much of the industry stops today, how the method evolved, and the Energy Institute's role. Click its heading to fold it away.

Everything is in one file, **`index.html`**. There's no server, no database, no sign-in and nothing to install. The optional AI assistant is built in as well.

## How the app follows the process

| Phase | Steps | What you do | Decision points in the app |
|---|---|---|---|
| **Scope** (what matters) | 0 Start · 1 Hazards · 2 Tasks | Record the study details. List the major accident hazards (MAHs). Find the safety critical tasks and rank them by consequence × human involvement. | First SCTA on this site? (run a pilot) · Are the main hazards clear yet? · Do good HAZOP / bow tie studies exist? · Is the task list manageable? |
| **Analyse** (one task at a time) | 3 Understand · 4 Break down · 5 Failures | See how the task is really done: documents, interviews, walk-through. Break it into steps (HTA) and stop where probability × consequence is low. For each step ask "how could this go wrong?" using guidewords, and record the PIFs. | Is the HTA validated with an operator? · Is the failure credible? · Could it lead to a MAH? · More steps or failures to examine? |
| **Act** (reduce risk) | 6 Measures | Choose measures using the hierarchy of control, matched to the failure type. Decide Adopt or Reject for each against ALARP, with a reason, an owner and a due date. | Are nearly all measures retraining or procedures? (go back to Step 5) · Are violations widespread? (escalate) |
| **Learn** (improve) | 7 Review · Actions | Run the quality checks and look for signs of a weak study. Feed the results back, then pick the next task. | Any signs of a weak study? (fix that step) · More tasks to analyse? (back to Step 3) |

The coloured bar at the top always shows where you are. Click any step to jump to it. The **Tools** group holds the procedure builder, the audit card and incident investigation. Loop-back buttons take you straight to the step the flowchart sends you back to.

## Using it

1. Open the app and click **+ New study**, or **Open the worked example** to see a finished study: gas blow-by from a separator to a bullet tank.
2. Work through the steps from left to right. Use **Next step →** at the bottom of each screen.
3. Your work **saves automatically** in your browser as you type.

### Outputs

| Button | What you get |
|---|---|
| **Report** | A full report with the logo, ready to **print or save as PDF** |
| **Excel** | A workbook with one sheet per step plus the action register |
| **Download** | The study file (`.scta.json`) to keep, share or bring back with **Open a study file…** |
| **Actions** → *Download as CSV* | The action register on its own |

### Where your data is kept

Studies are stored **only in the browser on the computer you're using**. Nothing is sent anywhere. To keep a study safe, or to move it to another computer:

- click **Download** to save the `.scta.json` file, and
- store that file somewhere safe. A good place is a `studies/` folder in this GitHub repository (**Add file → Upload files**), so GitHub keeps every version.

Clearing your browser data deletes the studies saved in that browser, so download a copy after each working session.

## Deeper analysis built in

These features follow the current good practice for SCTA. Each one sits on the step where you need it.

| Where | What it does |
|---|---|
| **Step 1 Hazards** | A **risk assessment context** card records why the study is being done, the risk band, and how much credit the risk assessment gives to people. Each MAH has a **safeguards table** of its bow-tie barriers, numbered 1.1, 1.2 and so on. For each barrier you record whether it prevents or mitigates, whether it is engineered or human-reliant, the credit given to people, and whether it was found degraded. A **pre-check** then flags weak assumptions automatically. For example, it flags an MAH with no engineered prevention (so a single human error leads to the MAH), more than 10× credited to an operator, or training listed as a barrier. |
| **Step 2 Tasks** | **Bow-tie link-up.** Tick the barrier codes each task delivers, maintains or tests. A table lists every barrier with the tasks behind it. Any human-reliant barrier with no task shows in red, with a **+ Create task** button. |
| **Step 3 Understand** | **Task-wide PIFs** are described once, marked + (helps) or − (hurts) and rated 1 to 9. A **fatigue check** averages time at work, sleep and shift rotation. A **workload check** covers overload, underload and a sudden switch from quiet to busy. |
| **Step 4 Break down** | Each step has **Step details**: who, where, the activity type, whether it is a critical step (⚑ MAH), and a plan for its sub-steps. Monitoring, checking, retrieval and diagnosis steps get **cognitive task capture** questions. An **HTA rules check** flags steps that don't start with a verb, more than about 9 steps across, missing plans and no critical steps. |
| **Step 5 Failures** | The guideword families that fit the step's activity type are **highlighted**. There are two new families: information entry and monitoring. Cognitive steps get **CADET prompts**. Each failure asks whether an independent engineered safeguard exists. If there isn't one, the failure is flagged as a **single-point human failure**. Each PIF gets a specific description, a + or −, and a rating from 1 to 9. |
| **Step 6 Measures** | Single-point failures are flagged until an engineering measure (levels 1 to 4) is adopted for them. Each failure has an **ALARP statement**, and each measure has a **point of leverage** tick. |
| **Step 7 Review** | The **HRA Health Check** scores 10 quality markers from 1 to 10, for a total out of 100. It suggests scores worked out from the study. **Feed back to the risk assessment** lists, for each MAH, the human-reliant safeguards, critical steps, single-point failures and degraded safeguards. |
| **Tools → Procedure** | The **procedure builder** turns the HTA into a procedure. It has sections, plans, roles, comments, ⚠ WARNINGS before critical steps and ⛔ HOLD points. **Suggest** drafts a warning from the failure analysis. Print the procedure to PDF or **download it for Word**. |
| **Tools → Audit card** | The **GATEWAY-style audit card** turns an analysed task into an audit tool for similar tasks. It shows each task stage, why it matters, what to look for, how it fails, improvements and points of leverage, with blank columns for the auditor. It also lists PIF questions for each failure type. Print it or export it to Excel. |
| **Tools → Incidents** | **TABIE incident investigation** records the accident sequence in 5 levels and the events as a task analysis. For each event it records the failures that occurred and those that could have occurred, with PIFs rated as they were at the time. It also shows a PIF profile with a Quality Index, and the PIFs that recur across incidents. Tasks linked to an incident **move up one priority band**. |

The report and the Excel workbook include all of these. Excel has new sheets for safeguards, task-wide PIFs, cognitive task capture, the Health Check and incidents. The AI assistant fills the new fields too:

- Step 1: safeguards
- Step 2: barrier links
- Step 4: roles, activity types and critical steps
- Step 5: single-point failures and specific PIFs
- Step 7: Health Check scores

Study files from earlier versions open as before. Their new fields start empty.

## AI assistant

Every step from 1 to 7 has an **✨ AI assistant** panel. Add your documents, press the button, and review the suggestions. Nothing goes into the study until you tick it and press **Add selected to the study**. You can then edit everything as normal.

| Step | Add these | The assistant suggests |
|---|---|---|
| 1 Hazards | QRA, HAZOP worksheets, fault trees, bow ties, LOPA, safety case / COMAH extracts | The major accident hazards, with their sources, worst outcomes and how they happen. Duplicates across studies are merged. |
| 2 Tasks | Task or procedure lists, SOPs, HAZOP / LOPA / bow tie human actions | Safety critical tasks linked to the MAHs, rated for consequence and human involvement, with the reason each was chosen. Also task types the documents miss. |
| 3 Understand | Interview notes, discussion points, walk-through notes, the SOP | Who does what, work as done compared with work as imagined, the PIFs noticed, and follow-up questions. |
| 4 Break down | The SOP and interview notes (files from Step 3 are kept) | Goal 0, Plan 0 and the numbered HTA steps, with stop / break-down decisions. |
| 5 Failures | Optional: incident reports, more notes | Human failures for each key step, using the guidewords, with the failure type and the PIFs. |
| 6 Measures | Nothing extra needed | Measures for each kept failure, working down the hierarchy of control. **You make the ALARP decision.** |
| 7 Review | Nothing extra needed | Weak spots in the study, plus the executive summary, key findings, feed back and conclusion for the report. |

Files can be PDF, Word (.docx), Excel (.xlsx), text or images. They are used only while the page is open and are not saved in the study.

### Two ways to use it

- **One click, with your own Claude API key.** Click **✨ AI** at the top, paste a key from [console.anthropic.com](https://console.anthropic.com/settings/keys), and save. You pay Anthropic per use, usually a few cents per step and up to about a dollar with large documents. The key is kept only in that browser and is sent only to Anthropic. It is never put in study files.
- **No key: copy and paste.** The button becomes **Prepare prompt for Claude**. Copy the prompt, paste it into [Claude](https://claude.ai/new), attach any PDFs or images it lists, then paste Claude's reply back into the app.

The assistant uses Claude Opus 5.5. **Check your company's rules before you send plant documents to an external AI service.** Treat every suggestion as a draft for the study team to challenge in the workshop.

## Publish it on GitHub Pages (5 minutes)

1. Put **`index.html`** and this **`README.md`** in the root of your repository: **Add file → Upload files**, then **Commit changes**.
2. Open **Settings → Pages**.
3. Under *Build and deployment*, choose **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/ (root)`**, then **Save**.
4. After a minute or two, the page shows your app's address, for example `https://<your-account>.github.io/<repository>/`.

On a free GitHub plan, Pages needs the repository to be **public**. Your studies are not published, because they stay in each user's browser or in the files you choose to upload.

You can also just double-click `index.html` on your computer to use it without the internet.

## Updating the app

Upload a new `index.html` over the old one. Your saved studies are unaffected, because they live in the browser, not in the file.

## Note on the method

The steps, guidewords and performance influencing factors follow the Energy Institute's published approach to SCTA. They are paraphrased in plain language. The guidance itself is not reproduced here, so use your own licensed copy for the full method. The app supports the analysis and does not replace competent human factors judgement.

---
© risk2Safe. *Safety up. Risk down.*
