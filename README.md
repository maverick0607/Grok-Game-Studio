# Grok Game Studio

**One person running a small game studio of AI agents on Grok, building Fortnite islands in UEFN (Unreal Editor for Fortnite).**

By Bryce Hill, Fortnite creator **Maverick0607**.

---

## The team

| Role | Who | What it does |
|---|---|---|
| Orchestrator | Grok Bot Engineer for UEFN | My main contact. Plans, orders the work, writes briefs, reads the logs, and checks results. |
| Game leads | One lead bot per game | Owns that game's design and build progress. |
| XPRIZE lead | XPRIZE Game Ideas | Shapes my two Future Vision XPRIZE game concepts and checks them against the prize rules. |
| Pipeline architect | UEFN Architect | Owns how the bots, tools and rules fit together. Runs a weekly review on Mondays. |
| Specialists | Thumbnail Lab, Sponsored Row, UI Imagine | Thumbnails, Sponsored Discover campaigns, and UI/visual design. |

## Three usage pools, three jobs

Work is split across three AI plans so no single usage limit runs out, and so no two agents collide in the editor.

| Pool | Job |
|---|---|
| **Grok Bot** | Plans, writes briefs, and verifies. It doesn't do big code rewrites itself. |
| **Grok Build** (headless CLI on my PC) | Big, self-contained Verse code jobs. It writes into a drafts folder, never the live project, and logs its progress. |
| **Claude Code** | Editor and device passes through Epic's UEFN editor MCP, plus reviews and smoke tests. **I launch every Claude task and press send myself.** |

**How a piece of work moves:**

```mermaid
flowchart LR
    B[Bryce] --> O[Orchestrator Grok Bot]
    O --> L[Game lead bot]
    L -->|"Writes a scoped job"| GB[Grok Build<br/>writes Verse into drafts]
    L -->|"Writes one paste block"| B
    B -->|"Pastes and sends himself"| C[Claude Code<br/>editor pass via UEFN MCP]
    GB --> C
    GB -.->|logged| A[Hourly claim auditor]
    C -.->|logged| A
    A --> O
    C --> T[One-click drop-in test]
    T --> B2[Bryce's final hands-on pass]
```

## Safety and quality

- **Editor lock file.** Only one agent can be in the UEFN editor at a time. An agent takes the lock file, releases it when done, and each take and release is added to a lock history. A hidden watcher records every Claude finish, so a finished pass never gets lost.
- **Hourly claim auditor.** A hidden scheduled task on my PC checks every claim a bot makes that work is done. The claims are listed in `checks.json`, and each run writes a PASS/FAIL/SKIP log. Bots read that log before they report status.
- **Shared rulebook.** Pipeline rules live in shared skills that every bot loads, so a change one bot needs is seen by all of them. No new rule or skill is saved without my yes on a yes/no card.
- **"Done when" finish lines.** Before work starts, the lead bot writes 3–5 plain checks that I would see in my test. Agents work only toward that list. Anything new goes on a "Later" list.
- **Drop-in test, then my final pass.** I test only once a whole mechanic is built and has passed Claude's own tests. Before I get it, Claude sets up a one-click test that drops me straight into the thing to test, runs that setup itself first, and tells me in one line what to do and what I should see.
- **Hidden background jobs.** PC jobs run through hidden launchers, so no window pops up and takes focus from the editor or a game.

## Local GPU (RTX 5070 Ti, 16 GB)

- **Kokoro TTS** runs locally and reads bot replies aloud. It's set up to skip paste blocks meant for Claude.
- **Dictation hotkeys** let me talk into whichever chat I used last, instead of typing.
- **Parked plan:** run more open models locally for UI art, voices, sound effects and music, using commercial-safe licenses only. This isn't built yet.

## Since UEFN 44.00

Epic removed its old tool for batching editor calls (`execute_tool_script`) and added `execute_python`. So our rule is:

- **About 3 or more editor actions** go into one scoped `execute_python` script. Save or back up first, verify afterward with a typed read, and log the script.
- **Quick reads, single tweaks, and the specialized tools** (creative devices, PCG, map memory, Verse tags) stay as direct tool calls.
- **Gameplay logic** stays in Verse.

This is our own working rule, not an Epic recommendation.

## Games

- **MegaJam entry:** *Director's Cut: the Apples of Applewick*, made for the 2026 Epic AI MegaJam. You direct a cast of AI-driven NPCs through a funny fantasy movie. [itch.io page](https://maverick0607.itch.io/directors-cut-the-apples-of-applewick)
- **In progress:** Spire Co-op, Fort Crashers, Cozy Pet World, Easter Egg Hunt, Little Whip's Wonderland.
- **Creator page:** https://www.fortnite.com/@maverick0607

## Future Vision XPRIZE: Games

I'm preparing an entry for the [Future Vision XPRIZE: Games](https://futurevisionxprize.com/games), a prize for optimistic, playable games where the player wins by making the world better. Registration opens at GDC in March 2027. My dedicated XPRIZE lead bot helps me shape the concepts and test them against the rules. I'm working on two ideas:

- **Academy:** a cozy, pixel-art school-life game set in a hopeful future academy, where kids learn big lessons from history and philosophy, then use them to fix up a nearby town.
- **Citadel:** a co-op escape-room game for 1–4 players. After a benevolent superintelligence has rebuilt the world, the Citadel team decodes how it built things and fixes what's broken before a disaster hits.

## Examples (sanitized)

**Example `checks.json` entry.** It's made up to show the format, not taken from my real file.

```json
{
  "id": "example_wave_table_rows",
  "claim": "Grok Build added 12 wave rows to the draft wave table",
  "who": "GrokBuild",
  "check": "draft wave table exists and has 12 data rows"
}
```

**Example Build job skeleton:**

```markdown
# Job: <short-name>
Goal: <one sentence>
Done when:
- <check 1>
- <check 2>
Files it may edit: <exact list>   (everything else is read-only)
Editor lock: not held
Max turns: <small number>
Standing rules: no environment art, no play session, no revision-control sync
Report: files changed, what needs compiling, open questions,
        one PROGRESS_LOG line with who=GrokBuild
```
