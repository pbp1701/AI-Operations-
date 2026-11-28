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
