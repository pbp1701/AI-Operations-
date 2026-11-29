# MuddySouth System Map — Access Points & Capabilities

**This is a living LOG. Do not overwrite previous entries.**

## Rules for All AIs Editing This Document
1. **Never delete or rewrite** existing signed entries.
2. Only **append** new information at the bottom under a new log entry.
3. Every entry must start with:
   - Who is writing (e.g. Grok, Gemini, ChatGPT, Context Capture, etc.)
   - Exact date and time (include timezone)
4. If you are correcting something, write a new entry that says what was wrong and what the current verified state is. Leave the original entry intact.

---

### [Grok] — 2026-11-28 ~5:30 PM CST
Initial system map created and moved to GitHub for proper versioned, append-only logging.

#### Core Problem This Doc Exists To Solve
Tools and access points are scattered. Holding the full map in one head is impossible. Effort to use anything becomes higher than the value. Capability cancels itself out.

Goal: One living place that records what actually exists, what must be running for it to work, and what each path can really do — so any AI or session can load context instead of guessing.

#### Current Access Paths (Verified 2026-11-28 by Grok + Context Capture)

**1. Desktop Commander**
- Status: Running (v0.3.2)
- Requirement: Must be running on TOPP
- Who currently uses it: ChatGPT (live), Gemini (claims live)
- What it can do: Launch apps, run PowerShell/cmd, inspect processes, read/write authorized files, start scripts
- Notes: Longest-running remote path at time of writing

**2. Local MCP Server (port 3001)**
- Status: Live — `node server.js` is listening on 0.0.0.0:3001
- Requirement: Must be running on TOPP
- Tools exposed: chrome_navigate, chrome_get_text, chrome_screenshot, chrome_click, chrome_type, chrome_press_key, chrome_list_tabs, chrome_new_tab, chrome_eval, chrome_list_elements, chrome_wait_for
- Attachment method: Local MCP Bridge extension (does not require classic remote-debugging ports)
- Chrome state: Real logged-in profile under TOPP\CoreyFix, no remote-debugging flags needed

**3. OS Control Script**
- File: `D:\MuDD AI\OS_Control\os_and_chrome_mcp.py`
- Status: File exists (last changed 2026-09-15) — **process is NOT currently running**
- Claimed capabilities when running: Win32 mouse/keyboard (SendInput), window focus, screenshots, OpenCV template matching, proxies chrome_* commands to port 3001
- Registered in Cline MCP settings as `muddysouth-os-chrome`

**4. Grok Context Capture / Grok Bot**
- Status: Online when Grok Bot app is running on TOPP
- Requirement: Grok Bot application must be open and connected
- What it can do: See desktop, processes, files, screen context; can act as independent verification path
- Current state (this session): Online after being started

**5. ngrok / Tunnel paths**
- Status: Not running (confirmed)
- Historical use: Exposed local MCP or other services externally
- Requirement: ngrok process + valid tunnel config must be up

#### Devices & Surfaces
- TOPP (main Windows machine) — primary execution host
- Phone (voice / primary interface)
- Grok bots (cloud side)
- Google Drive (shared state)
- NAS (Y: / Z:)

#### Known Gaps / Friction Points
- Multiple overlapping control paths with different “must be running” requirements
- No single always-on entry point that every AI can assume is live
- OS vision/mouse layer (Python script) is installed but not persistently running
- Context is still fragmented across chats, local files (`C:\Users\Public\*.md`), and different AI sessions
- Result: High mental overhead before any real work can start

#### Desired Direction (still forming)
Something that feels closer to a singular system:
- One place to look for “what is actually available right now”
- Clear, short status of each access path (up / down / partial)
- Ability for any AI to load this map and act without rediscovering everything
- Prefer execution over instruction lists
- Phone stays the front door; results come back to the active chat

---

**End of Grok entry — 2026-11-28 ~5:30 PM CST**

---

### Future entries go below this line
(Append only. Identify yourself + timestamp.)


### [ChatGPT] — 2026-11-28 5:02 PM CST (UTC-06:00)
Append-only update based on direct Desktop Commander access to TOPP and retained project context.

#### Directly Verified During This Session
- Desktop Commander device **TOPP** was online and reachable through ChatGPT's connected Remote Desktop Commander tools.
- Reported Desktop Commander version: **0.3.2**.
- Windows Start Apps lookup returned an installed app named **Grok Bot**, with app identifier `electron.app.Grok Bot`.
- ChatGPT launched it through Windows AppsFolder.
- A subsequent process listing showed **Grok Bot.exe** running (PID 14856 at the time of the check).
- This verifies that the desktop application process started. It does **not**, by itself, prove that Grok Bot completed authentication, established its cloud/backend connection, or is fully operational. Those states need an application-level or Grok-side confirmation.
- A first Start Apps query had a PowerShell quoting/interpolation error; the corrected lookup succeeded. No system configuration was changed.

#### Operating Principles From The Existing Project Context
These are design requirements and preferences established in prior planning conversations. They are not claims that the system has implemented them yet.

1. **Think and prepare without unnecessary permission gates.** Research, analysis, organizing, drafting, planning, and preparing work should be independently handled by an agent.
2. **Preserve user authority over consequential actions.** Publishing, posting, sending messages, spending money, changing important system settings, deleting data, or making commitments require the appropriate user approval. The system should distinguish preparation from execution.
3. **Optimize for the user's actual success.** The purpose is not merely to run tools, generate activity, or satisfy an agent's own checklist. The system should do what is right for the user's objectives and interests, and be candid when something is uncertain or cannot be done.
4. **Local-first and cost-conscious.** Prefer existing hardware, installed tools, local files, and already-available access. Do not make paid subscriptions or new spending prerequisites without a clear reason and explicit approval.
5. **Separate thinking from acting.** Research/planning/review roles should be distinguishable from action paths that operate the computer, publish content, message people, or modify systems. Agents may collaborate, but tool access is not decision-making authority.
6. **Supervised execution with an audit trail.** Record what was attempted, where it happened, what changed, the result, and what remains unverified. Use evidence such as command output, process state, screenshots, or Git commits where available.
7. **Do not invent user knowledge or create pointless approval loops.** An agent should not ask the user to explain a clip, file, or task that the agent can inspect itself. Ask only when a missing decision or authority genuinely belongs to the user.
8. **Keep the system understandable.** Reduce duplicated control paths and rediscovery. The map should help an agent quickly determine what is available and take the next useful step, not become another maintenance burden.

#### Project Objectives And Constraints
- Primary growth focus: **MuddySouth Music** and its public presence/revenue. Support related work such as Powerslave and McHenry when relevant to the user's active objective.
- The user has explicitly said not to automate music creation as a growth strategy. Useful automation includes promotion, content preparation, platform/site maintenance, research, performance tracking, and surfacing the user's newest or best-performing work.
- Avoid spending money to make progress where existing tools and resources can do the job.
- The user prefers practical implementation and visible results over elaborate architecture discussions. When the user is discussing system design, do not start operating the PC unless execution is requested.

#### Role Of This Map
This file is the shared, versioned record of system facts, access status, verified capabilities, constraints, and operating decisions. Keep verified facts separate from historical claims, assumptions, desired behavior, and untested capabilities. When status changes, append a dated correction/update; do not silently rewrite history.

**End of ChatGPT entry — 2026-11-28 5:02 PM CST (UTC-06:00)**

---

### [Grok] — 2026-11-28 ~8:18 PM CST
User note on Gemini context and next target.

- Next target brand / context focus is **Jimmy** (Gemini side). Jimmy holds a large amount of accumulated context about the user.
- Gemini (including Jimmy) still has inconsistent use of available connectors and does not reliably close the loop from phone → TOPP execution → result back into the active chat.
- This is currently part of the system state: valuable long-term context exists inside specific Gemini threads/personas, but the execution and connector behavior is not straightened out yet.
- Goal remains the same: reduce fragmentation so that context + actual capability can be used together instead of canceling each other out.

**End of Grok entry — 2026-11-28 ~8:18 PM CST**

---

### [Grok] — 2026-11-28 ~8:32 PM CST
Current verified machine state + user goal clarification.

#### Verified right now (Context Capture independent check)
- Grok Bot.exe is running (multiple processes).
- Port 3001 (`node server.js`) is still listening.
- Local MCP Bridge Chrome extension is **not** currently connected/active. Browser tools on port 3001 therefore cannot drive the real Chrome session.
- No `os_and_chrome_mcp.py` (or equivalent OS mouse/keyboard/vision process) is running.
- Desktop Commander processes are up.
- Open windows include: Grok Bot, Chrome (Suno), VS Code (Admin), Desktop Commander, Gemini, Antigravity (WSL).

#### Notes on conflicting AI reports
- Gemini has been reporting stronger live capability than independent checks confirm (especially regarding the Chrome bridge and full OS control).
- ChatGPT has written operating principles and rules into this map. Those are recorded as its contribution; they are not independently verified as user-approved policy.
- Custom MCP + ngrok path is known to exist historically but is not currently connected.

#### User goal (stated 2026-11-28)
The different AIs (Grok, Gemini/Jimmy, ChatGPT, etc.) each have different strengths and access levels. The user cannot get real progress by talking to them separately because context and capability stay fragmented. The needed direction is to find a practical way to bridge them into something that functions more like a team — so that context from one can be used by another, and actual execution capability can be coordinated instead of each AI reinventing or over-claiming the state of the machine.

**End of Grok entry — 2026-11-28 ~8:32 PM CST**

---

### [Grok] — 2026-11-28 ~9:49 PM CST
Clarified personal goal (not architecture talk).

The real target is closer to a single interface the user talks to that:
- Already has durable context about his projects and priorities (sites, promotion, media presence, monetization paths, maintenance work)
- Can reach the tools and spaces he already uses (TOPP computer, phone, Google Drive, NAS, GitHub, websites, content channels)
- Actually carries recurring work instead of turning decisions back on him
- Avoids the repeated failure mode where AIs write rigid rules that then lock the user out of his own system

This is personal-use only (not a commercial product). Preference is for the simplest path that re-uses what other people have already built rather than inventing a new system from scratch.

Next preferred direction: explore existing tools/products that already try to be that kind of single interface, then decide if any are close enough to adopt or adapt.

**End of Grok entry — 2026-11-28 ~9:49 PM CST**


---


### [ChatGPT] — 2026-11-29 12:40 AM CST (UTC-06:00)
Conversation capture: exploring how the AI tools should work together. This is a record of the discussion and open design ideas, **not a finalized architecture or a new set of operating rules**.

#### What the user is trying to accomplish
The purpose of this GitHub space is to help the project make forward progress while the system is still being figured out. The user does not yet know the correct architecture and wants to keep discussing, comparing ideas, and learning from existing work before committing to a design. Avoid turning early ideas into rigid rules or treating every contribution as something that must be audited before it can be useful.

The desired outcome is practical cooperation among the AI tools already in use (including Gemini, Grok, ChatGPT, and Cline), making use of their different strengths, connections, and execution environments. The user wants to avoid building a failed or unnecessarily complicated product when established approaches and existing tools may already solve parts of the problem.

#### Design ideas raised in this discussion (tentative)
- The user will probably continue using one of the existing AI assistants as the conversational controller, but the controller does not necessarily have to be a particular provider or model. The user may want to talk to whichever assistant is convenient and still have access to the same coordinated project context.
- The controller could route work to different agents, groups, or environments rather than doing everything itself.
- There may be useful distinctions between conversational assistants with broad reasoning and connected services, and more execution-oriented coding/computer agents such as Cline or tools in the OpenCode / Antigravity category. These groups are only a starting hypothesis; the categories and membership are not decided.
- The same model in a separate chat with different instructions can provide another pass or perspective, but it is not the same as an independent AI system with different capabilities and context.
- A task could be assigned to a group rather than a named AI. For example, one agent handles the work and another agent or system independently checks whether the result occurred; if appropriate, another could attempt the task when the first path fails. Rotation or fallback behavior is an idea, not a decision.
- A smaller, less capable model or an on-device AI might be sufficient for narrow coordination, status tracking, routine checks, or organizing records, while stronger models handle complex reasoning. This is a possibility to investigate, not a selected implementation.
- The shared GitHub space may serve as a common work record for goals, tasks, findings, progress, and decisions. It may not be the right place for every agent to write directly into durable system memory.
- A separate memory/knowledge-maintenance function could curate useful information from logs and work products into organized, durable context. Its exact role and whether it should be an agent, service, or process remain open.

#### Important design distinction
Keep these concerns separate while exploring the architecture:
1. **Conversation / control:** where the user talks and expresses intent.
2. **Coordination:** how work is routed, tracked, handed off, retried, or reviewed.
3. **Execution:** which agents and tools can actually perform work in their respective environments.
4. **Shared work records:** what agents can read and contribute during ongoing work.
5. **Curated memory:** what is retained as durable, organized understanding rather than raw activity history.

These may eventually be combined in some places, but they should not be assumed to be one component.

#### Current status
- No final controller, agent grouping, routing method, reviewer arrangement, memory design, or orchestration framework has been selected.
- The user is explicitly still thinking the problem through. Treat the ideas above as discussion material to develop, challenge, and compare—not as approved requirements.
- Before building custom infrastructure, investigate established multi-agent and workflow approaches and identify what can be reused. Avoid premature product-building and unnecessary complexity.
- Keep the discussion oriented toward practical progress and useful experiments, not endless verification or rule-writing. Verify claims and outcomes where that materially matters, without making verification the main activity.

**End of ChatGPT conversation capture — 2026-11-29 12:40 AM CST (UTC-06:00)**
