# Changelog

## [1.8.0] - 2026-12-14

### Fixed

- **The `.pme` folder in Git** — it holds the port and token of the MCP server and the CLI bridge, and only **Prepare Workspace** kept it out of Git. The folder now has a `.gitignore` of its own, also in FREE.

## [1.7.0] - 2026-12-05

### Fixed

- **License check-in**: closing or reloading a VS Code window was not reported to the license server, and with
  several windows open only one of them checked in every two hours. Now every window checks in at its start and every
  two hours, and reports when it closes, as the privacy policy describes.

## [1.6.0] - 2026-11-28

### Added

- **One license for several computers**: the purchase page asks for the number of computers, and you get one license
  with that many seats — one license ID, one invoice. Each other computer activates it with **I already have a
  license**. During a subscription, **Change seats…** in the license panel adds computers or removes free ones;
  **Show price** shows the charge first.

### Changed

- **License documents**: EULA 1.2, Terms of Sale 1.2 and Privacy Policy 1.2 describe licenses for several computers.
  The license panel asks you to accept them once.

## [1.5.0] - 2026-11-27

### Added

- **Move a license to another computer**: **Release license from this computer** in the license panel gives the seat
  back. On the other computer choose **I already have a license**, enter the e-mail address, company and country of the
  purchase, then the code sent to that e-mail address. If the old computer is broken or out of reach, the new one can
  take its seat over; the old computer loses the license when it next starts the extension. A seat can change computers
  3 times in 30 days. Free trials cannot be moved.
- **License check at every start**: the extension confirms the license with the CMsoft license server at every start
  and every two hours while it runs. Without a connection PRO keeps working for 30 days after the last confirmation,
  and a reminder appears in the last week. Licenses CMsoft issues for computers without internet can work offline
  without this limit.
- **Blocked license**: if more computers use one license at the same time than it has seats, the license server blocks
  it. PRO features stop, and the extension shows the license number with a **Contact CMsoft** button. Once CMsoft has
  unblocked the license, **Refresh license status** brings PRO back.

### Changed

- **License validity**: the license panel, the **License** row of the **Connection** view and the CMsoft status bar item
  show the end of the license, and the panel shows the date of the next online check separately.
- **License documents**: EULA 1.1, Terms of Sale 1.1 and Privacy Policy 1.1 describe moving licenses, the online check
  and the automatic block.
- **License panel buttons**: **Refresh license status**, **Release license from this computer** and the other buttons of
  the license panel have an outline and a hover colour, so they look like buttons in every colour theme.

### Fixed

- **License panel after Activate License Key**: after you enter the key of another license, the panel shows that
  license's plan, renewal and seats right away, not the previous license's until **Refresh license status**.

## [1.4.0] - 2026-11-12

- **What's New**: after the installation and after an update that brings news, a *What's New* tab opens once — in the
  VS Code window you work in — with what the version brings (FREE / PRO, links into the user manual) and the videos of
  the CMsoft channel on YouTube, the first one
  [*AI Writes PLC Program for Emerson PAC Machine Edition*](https://youtu.be/5x2CGgJvYmo): an AI agent writes the
  program of a hydraulic station in Ladder with this extension, from the specification to the PACSystems Simulator.
  **CMsoft Import for PAC Machine Edition: What's New** in the Command Palette opens it again.
- **Ladder blocks written by AI agents (or by hand)**: a Ladder block exported to PAC Machine Edition may now carry only
  the positions and the connections of its elements — the export computes what PME needs on every element (the
  instruction ids, the flags that draw the links of parallel branches, the wires), moves coils to the last column and
  operands next to their pins, and says which element is wrong and why when PME would drop or misread a rung (before,
  PME dropped such contacts and coils silently and failed on boxes with *0x80010105*). Supported: contacts (normally
  open, closed, transitions), coils (normal, negated, set, reset), timers (TMR, ONDTR, OFDT), compares, RANGE, math,
  MOVE, conversions and CALL. Blocks PME exported stay byte for byte as they are.
- **Ladder blocks taller than 10 rows**: the export writes the size of the drawing PME needs (PME took 10 rows when a
  file gave none and failed with *0x80010105* on any rung below them - an AI agent hit it with blocks of 24 rungs and
  more), and raises the size of a block PME exported when rungs were added to it.
- **A guide to the project and its XML files for AI agents**: **Prepare Workspace** writes
  `.github/instructions/emerson-import-xml.instructions.md` (Claude Code reads it through `CLAUDE.md`, Copilot for every
  file) - how a PAC Machine Edition project is organized, how its blocks, data types, variables and hardware files are
  built, and how to write new ones from scratch that PME compiles: what PACSystems Structured Text accepts (built-in
  functions as statements, `TON` / `R_TRIG` instances, no `T#` literals, no `%` addresses, no implicit conversion),
  the Ladder grid and its boxes, arrays, retentive rules, memory and system variables, the steps of a new project and
  the messages of the compiler with their fixes - each verified by exporting to PME 10.7 and validating. The Ladder
  rules moved there from `emerson-import.instructions.md`.
- **MCP calls longer than 5 minutes kept their answer**: the MCP server answered a tool call as plain JSON only when
  the tool had finished, and MCP clients on Node's fetch (the MCP SDK and the agents built on it) give up after 5
  minutes. The answer is an event stream (`text/event-stream`) with a keep-alive line every 15 seconds now; a script
  reads the JSON message from its last `data:` line, as the PowerShell and Python examples of the user manual (section
  12.6) do now.
- **One entry per block in the Explorer**: the `.st` file of a Structured Text block sits below its `.xml` — expand the
  `.xml` to reach the code, as a block is one item in PAC Machine Edition. When it imports Structured Text blocks (and
  when a workspace with imported ones opens), the extension turns on VS Code's file nesting in the workspace settings
  (`.vscode/settings.json`: `explorer.fileNesting` — the pattern `*.xml` nests `${capture}.st`, the nests start
  collapsed). A workspace that turned `explorer.fileNesting.enabled` off is left as it is; the new setting
  `emersonImport.nestStFiles` (on by default) turned off leaves the workspace settings alone. The files stay two files.

## [1.3.0] - 2026-10-27

- **Exporting the variable list no longer changes the project**: `Variables.xml` goes to PAC Machine Edition without the
  elements of structured variables and function block instances (`Pump1.Cmd`, `Pump1Ctl.Reset`) and without the variables
  of function block types (`PumpFB.LastContactor`) — PAC Machine Edition creates them together with their variable. Before,
  it rejected some of them and created a global variable (`Pump1_Cmd`, …) for each of the others. **Variables** is no
  longer ticked by default in **Export Target Folder to PME**.
- **Export Target Folder to PME** on `Logic` or `Data Types` exports from the folder of the target with only that part
  ticked. On any other folder it says that the folder holds nothing to export and changes nothing; the AI tools and the CLI
  answer the same (*Nothing to export*).
- **Deleting blocks without a file**: the confirmation names the blocks that will be deleted; the option without **Logic
  blocks** is refused with a message instead of doing nothing; an empty `Logic` folder never deletes a block.
- **Clearer messages**: the confirmation of a folder export names the parts in words (*data types and logic blocks*);
  **Export File to PME** shows its result (*LevelControl.st exported to Target1 - 0 created, 1 updated*); the question after
  an export reads *compile Target1 now?* for a file and a folder alike.
- **Auto Confirm Exports** no longer skips the confirmation when an AI assistant hands the project over to a PAC Machine
  Edition window (`pme_open_in_pme`).
- **Walkthrough**: *Get Started with CMsoft Import for PAC Machine Edition* (**Welcome: Open Walkthrough…**) — seven steps
  with links into the manual.
- **Better instructions for AI assistants** (**Prepare Workspace**): Structured Text of PAC Machine Edition 10.7 has no
  `TRUE` / `FALSE` (a BOOL is `1` / `0`), how a block declares a new variable, and the rules of the folder export.
- **Log**: a compilation that found errors is no longer reported as a failed call, and a refusal of the FREE plan is
  logged once.

## [1.1.0] - 2026-10-26

- **User manual in the extension**: **Open User Manual** and **Search the User Manual** show the complete manual in VS
  Code's Markdown preview — installation, what PAC Machine Edition needs, connecting, import, export (a file, a target
  folder, new blocks, deleting blocks, hardware and EGD, the FREE limits), compiling and the **Problems** panel, a worked
  example from the import to a tested change, the Copilot tools and `@pme`, the MCP server, the CLI bridge, settings,
  license and troubleshooting.

## [1.0.0] - 2026-10-26

- **First version**: work on Emerson PAC Machine Edition 10.x projects of PACSystems controllers from VS Code. The
  extension drives PAC Machine Edition through its automation interface and starts it hidden; PAC Machine Edition must be
  closed while the extension is connected.
- **Import** into the workspace: logic blocks as PLCopen XML as PME exports them, Structured Text also as a plain `.st`
  file, user defined data types, the variable list, the hardware configuration and Ethernet Global Data (`EGD.zip` and its
  `EGD.xml`) — one item, a target or every PLC target of the project. The `Logic` and `Data Types` folders mirror the
  project; unchanged blocks come out byte for byte the same, so the folder can be kept under version control.
- **Readable XML**: PME writes blocks, data types, `Variables.xml` and `Hardware.xml` on one line — the import indents
  them, one element per line (setting `emersonImport.formatXml`, on by default). The export to PME removes the indentation
  again, so PME reads exactly the file it wrote.
- **Export** back to PME: a single file — an edited `.st` is merged into its block — or a whole target folder (data types →
  variables → blocks, each block after the function blocks it uses; hardware and EGD on request; optional deletion of
  blocks without a file, never `_MAIN`). A ZIP backup of the project is written before the first export of a session, and
  the project is saved after every export. When PME refuses a new block, the empty block it leaves behind is removed and
  the message says why (for example a function block that is not in the project yet).
- **Compile Target (Validate)** checks the target and builds what changed since the last build; **Rebuild Target (Compile
  All Blocks)** compiles every block again, like *Clean Build Folders* + *Validate* in PME. Both from the **Project** view,
  the Explorer and the editor of an imported file, and for AI agents (`pme_compile`). PME's errors and warnings appear in
  the **Problems** panel — a click opens the `.st` of an ST block at the line PME reports, the `.xml` of an LD block (the
  rung is in the message), `Hardware.xml`, `EGD.xml` or the file of a function block that differs from the Toolchest.
- **Connect** asks for the project first — the file dialog opens in the PME project store: the `.SwxCF` of a project or a
  project backup (`.zip`) — and only then starts PAC Machine Edition; nothing starts when the dialog is cancelled.
  **Select Project** and **Open Project File or Backup** use the same dialog.
- **One connection at a time**: clicking Connect again while PME starts, opens a project or closes starts no second
  session; a second VS Code window is told that PAC Machine Edition is connected in another window and offered **Connect
  Again**.
- **Progress**: Connect, opening a project and Disconnect show a notification with a progress bar and the current step,
  and a spinner in the **Connection** view, the **Project** view and the status bar.
- **Closing VS Code closes PME**: closing the window (or *Reload Window*) while connected also closes the hidden PAC Machine
  Edition, within about half a minute; a window that connects meanwhile waits until it has closed.
- **Back Up Project (ZIP)**, **Open Project File or Backup** (a backup is restored into the project store, never over a
  project) and **Open Project in PAC Machine Edition** (hands the project over to a PME window and ends the session).
- **PME stays usable**: the connection works only while PAC Machine Edition is closed — the **Project** view says so, and
  Connect asks to close an open PME window and offers **Connect Again**; Disconnect closes PME; a hidden PME left by an
  earlier session is ended; prompts of PME that would block are answered or cancelled; PME's *Recent Projects* list is not
  changed.
- **AI assistants (PRO)**: Copilot Language Model tools (`pme_*`), the `@pme` chat participant, a localhost MCP server and
  an opt-in CLI bridge; **Prepare Workspace** writes the instructions for AI agents — the PME file formats and rules — into
  the workspace.
- **FREE plan: 10 objects per import or export, 15 minutes between operations.** One operation (Import to Workspace,
  Import Target, Import Entire Project, Export File or Export Target Folder to PME) moves at most 10 objects in either
  direction: a block counts one (a block file with several POUs counts each), a data type one, the variable list, the
  hardware configuration and EGD one each. The next import or export is possible 15 minutes after the previous one has
  ended — in every VS Code window and after a restart. An operation over the limit is refused before anything is read or
  changed, and the dialog says what the limit is and when the next operation is possible. PRO and the free trial have no
  limits, demo mode neither.
- **Compile after an export is PRO**: in the FREE plan the setting `emersonImport.compileAfterExport` acts as `never`; the
  first export of a session says so once, with **Compile Target (Validate)** and **Buy License**. Compile Target (Validate),
  Rebuild Target and `pme_compile` stay FREE.
- **License**: FREE and PRO, a 14-day trial, monthly or yearly subscriptions; licenses are issued to the company and
  country named in the order. The End User License Agreement, the Terms of Sale and the Privacy Policy (`LICENSE.md`,
  `TERMS.md`, `PRIVACY.md`) ship with the extension and open from the license panel.
