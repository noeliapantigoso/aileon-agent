# Aileon

A personal agent that runs experiments on your life to move you toward a goal.

You tell it what you are aiming at. It plans your days around that, watches what
actually happens, proposes one small experiment at a time ("two weeks of deep work
before noon: does completion go up?"), checks in on it, and keeps what worked. It
lives in Telegram, wakes up on its own every hour, and is allowed to stay silent.

## The idea

Two sources, combined:

**Jordan Peterson's practical principles, applied instead of quoted.** Aim at
something. Break the goal down until the next step is small enough that you will
actually do it. Keep the contract you made with yourself. Reward clumsy first
attempts. Five areas of life at 80% beat one at 150%. I distilled fifteen of these
from his lectures into a small knowledge base (`backend/seed_principles.py`): each
one has the principle, when it applies, the personality traits it matters most for,
and one concrete action. The agent reads them on every turn and uses the ones that
fit the moment, to shape a plan or an experiment rather than to lecture.

**The architecture of [Hermes Agent](https://github.com/NousResearch/hermes-agent).**
A long-running agent with its own memory, skills written as markdown that the agent
can create and edit itself, a scheduler, and a messaging gateway. Aileon follows
that shape, down to the SQLite schema conventions, and points it at one job: a
single person's life.

The loop that ties them together is the experiment. A goal says where you want to
be; an experiment is a time-boxed hypothesis about how to get there. The agent
always keeps one running, picks the next one from what you keep complaining about
or from patterns it found in your week, and treats a failed one as data.

## Architecture

```
                 Telegram  (text; polling at home, webhook in the cloud)
                     │
                     ▼
┌────────────────────────────────────────────────────────────────────┐
│  Agent core — LLM as router, function-calling loop (≤ 8 steps)      │
│                                                                    │
│  system prompt, rebuilt every turn:                                │
│    profile · date and time · today's agenda and tasks              │
│    relevant memories · principles · insights · matching skills     │
└───────┬───────────────────┬──────────────────┬─────────────────────┘
        │ tools             │ delegates        │ reads / writes
        ▼                   ▼                  ▼
  goals, key results   Planner subagent     Memory (4 layers)
  tasks, experiments   own loop, calendar   SQLite, one file
  reminders, skills    tools only           + Mem0 (optional)
  MCP tools
        ▲
        │ same agent, same tools
┌───────┴────────────────────────────────────────────────────────────┐
│  Hourly tick — one endpoint, cron read from skill frontmatter       │
│    every hour   proactive wake-up: look, act, then speak or not     │
│    01:00        plan the day into the calendar                      │
│    Sunday 20:00 weekly analysis: patterns, self-tuning, cleanup     │
│    any time     one-off reminders the agent scheduled for itself    │
└────────────────────────────────────────────────────────────────────┘
```

### Agent core

`backend/app/agent/core.py`. One model call decides which tools to use; there is no
hand-written intent router. The system prompt is assembled per request by
`prompt_builder.py`, and `build_user_context` is the single place where "who this
person is" gets put together. Chat, planner and weekly analysis all use it, so a new
kind of fact about the user reaches all three.

Calendar work goes to a **planner subagent** (`planner.py`) with its own loop and a
narrow toolset: it fills the day respecting goals, experiments, energy levels and
productive hours, applies edits, and runs the end-of-day review.

### Skills

Markdown files with YAML frontmatter in `backend/skills/`. A skill tells the agent
how to do something: propose an experiment, decide what to remember, review a day.
The relevant ones are injected by trigger. The agent can write new skills at runtime
(`save_skill`), and a custom skill overrides a built-in one of the same name.

A skill with `schedule` and `job` in its frontmatter is also a scheduled job. Adding
a recurring behaviour is editing a markdown file; no scheduler configuration changes.

### The proactive cycle

`backend/app/services/proactive.py`. Every hour the agent wakes with its full
toolset, looks at the real situation (calendar, tasks, experiments due for a
check-in, days since the user last wrote) and may act before deciding whether to
say anything. `stay_silent` is a tool and a valid outcome.

Responsibilities are split on purpose:

- **Code enforces the hard limits**: quiet hours, a daily message cap and a minimum
  gap between messages. The agent can make them stricter by editing its skill, never
  looser.
- **The model decides everything else**: whether to talk, about what, and what to do
  first.

### Experiments

`backend/app/services/experiments.py` and `backend/skills/experiments.md`. An
experiment has a hypothesis, a duration, a check-in cadence and a history of
entries. Overdue check-ins surface in the proactive cycle. When none is running,
pressure to propose one grows with the days since the last one closed, so it does
not depend on the model remembering. The weekly analysis closes stale ones:
completed when time is up, abandoned when there was no activity.

### The weekly loop

`backend/app/services/insights.py`. Every message is tagged by a cheap model with
sentiment, energy, topics, how much the user hedged and whether they committed to
something. On Sunday the agent aggregates the week, extracts two or three patterns
the user probably has not noticed, and stores them as insights that are quietly
injected into later conversations.

The same run tunes the agent's own assumptions from evidence: peak and low-energy
hours from real completion rates, focus-block length, working hours, and how far
off time estimates tend to be. Each change is written to `profile_history` with its
reasoning and confidence.

### Memory

Four layers (`backend/app/services/memory.py`):

| Layer | What | Where | When it is read |
|---|---|---|---|
| Short term | Recent messages of the conversation | In process, restored from `history` | Every turn |
| Work context | Today's agenda and pending tasks | Calendar and Notion, 5-minute cache | Every turn |
| Profile | Who the user is, in short prose entries | `profile_entries` | Always, whole |
| Episodic | Durable facts | Mem0, semantic search | Only when relevant |

Rules the agent follows (`backend/skills/memory-management.md`):

- **Profile or episodic?** One test: does this change how to treat the person even
  when the conversation is about something unrelated? If yes, profile. The profile
  costs tokens on every turn, so it stays small.
- **Facts, not instructions.** "Trains six days a week", never "always leave time
  for the gym". An imperative gets re-read later as an order and overrides what the
  person is asking for now.
- **Say what you saved.** After every write the agent quotes the exact text and
  where it went. The user can list, correct and delete everything.
- **Observed is not the same as stated.** What the agent notices from the calendar
  is stored marked as observed, so it can later see the gap between what someone
  says and what they do.

Storage is one SQLite file with a real table per thing (`backend/app/storage/schema.py`):
`profile_entries`, `calibration`, `daily_context`, `history`, `experiments`,
`insights`, `principles`, `proactive_log`, `profile_history`, `agent_queue`,
`skills`, `mcp_auth`. It started on Firestore, moved to a document-store adapter
over SQLite, and then to typed tables so the database can filter on fields instead
of loading every row into Python.

#### In progress: memory updates

The part still being worked on is how a memory changes after it is written.

- **Updating instead of stacking.** Profile entries already support `replaces`, and
  every profile change is kept in `profile_history`. Episodic facts do not have this
  yet: a new fact about the same thing sits next to the old one.
- **A relevance floor for retrieval.** Episodic search returns a fixed number of
  results ranked by similarity, so weak matches still reach the prompt.
- **Contradictions.** Using the observed/stated mark to notice when the two
  disagree, instead of holding both.
- **Episodic memory in the same SQLite file**, so the whole agent is one file with
  no external memory service.

### Integrations

All optional. The only required setting is a model.

| Integration | For |
|---|---|
| Telegram | Daily conversation; a second bot can carry the agent's activity log |
| Notion | Tasks, goals and key results, through typed tools or Notion's hosted MCP server |
| Google Calendar | The day planner |
| Mem0 | Episodic memory |
| MCP | Any remote MCP server; its tools reach the model like hand-written ones |

Without an integration its tools are simply not offered to the model.

## Run it

```bash
cd backend
cp .env.example .env        # set GEMINI_API_KEY; everything else is optional
docker compose up -d
```

This starts the agent and a small container that calls the hourly tick. Telegram
runs in polling mode, so no public URL is needed; it was built to sit on a
Raspberry Pi or any small machine. Everything the agent knows is in `data/aileon.db`.

Optional setup scripts: `seed_principles.py`, `setup_calendar_oauth.py`,
`setup_notion.py`, `setup_notion_mcp.py`.

## Layout

```
backend/app/agent/       core loop, planner subagent, prompt builder, skills, tick, tools
backend/app/services/    memory, experiments, principles, insights, proactive, integrations
backend/app/storage/     SQLite schema and access
backend/skills/          built-in skills (markdown)
backend/personality_types/  reference notes the user can opt into
docs/                    Notion schema
```

## Status

A personal project that I ran daily for myself. Models are Gemini through Google AI
Studio or Vertex AI. Voice input and streaming are stubbed out, not finished.
