# Agentic Ops Stack

**AI agents that take the operational work off a performance-marketing account manager: account monitoring, creative production, Google Ads, landing pages, inbox and client reports. Built on Claude Code + MCP. The agents do the work; the human keeps the decisions.**

Each agent is a declarative workflow spec, triggered on a cron schedule or on demand. It loads a shared policy layer, pulls data through MCP servers (Glorya, Front, Slack, Google Calendar, Docs), decides, and hands everything with client impact back to a human as a draft.

```mermaid
flowchart LR
  subgraph T[Trigger]
    C[Cron scheduler<br/>local + cloud]
    U[On demand<br/>landing page · Google Ads check]
    S[(state.json<br/>inbox triage: lastRun · handled IDs)]
  end
  subgraph R[Agent runtime · Claude Code]
    P[Policy layer<br/>CLAUDE.md: client registry, SOPs,<br/>shared target CPL · task schema]
    O[Orchestrator agent<br/>reads SKILL.md spec]
    O --> S1[Subagent 1] & S2[Subagent 2] & S3[Subagent n]
    G{{Guardrails<br/>read-only · draft-first · injection-safe}}
  end
  subgraph M[Tool layer · MCP]
    GL[Glorya<br/>campaigns · reports · tasks]
    FR[Front<br/>inbox · drafts]
    SL[Slack]
    CA[Google Calendar]
    DO[Docs / Drive]
    BR[Browser<br/>mobile · network · forms]
  end
  subgraph Out[Output]
    D[Email drafts]
    TK[Glorya tasks]
    TB[Calendar timeboxes]
    RP[Reports · playbook]
    LP[Landing pages<br/>preview → publish]
    CR[Image + video ads<br/>0–3 per account/week]
    EC[Google Ads Editor CSVs<br/>keyword changes · ad drafts]
    H[Slack DM → human approval]
  end
  C -->|starts| O
  U -->|starts| O
  P -->|loaded every run| O
  O <-->|tool calls| M
  S <--> O
  M --> Out
```

## Agents

| Agent | Schedule (cron) | What it does |
|---|---|---|
| [Inbox triage](agents/front-email-update/WORKFLOW.md) | `15 8 * * 1-5`, `0 12 * * 1-5`, `30 16 * * 1-5` | Classifies every new conversation into A–E, archives spam, auto-answers two narrow cases, drafts the rest, flags escalations |
| [Morning briefing](agents/morning-briefing/SKILL.md) | `0 8 * * 1-5` | Collects calendar, tasks and weekly plan, prioritises "finish before start", timeboxes the day around fixed meetings |
| [Weekly account check](agents/weekly-account-check/SKILL.md) | `30 6 * * 1` | Fans out all active accounts to parallel subagents, scores each account red/amber/green against its target CPL, creates tasks, sends the weekly plan |
| [Friday client reports](agents/friday-client-reports/SKILL.md) | `0 13 * * 5` | Week-over-week KPIs per client, best/worst ad, evidenced actions, report drafted in the right email thread |
| [Industry playbook](agents/branchen-playbook-update/SKILL.md) | `0 9 1 * *` | Re-clusters clients by industry, recomputes 30-day benchmarks, flags data gaps |
| [Creative engine](agents/creative-engine/SKILL.md) | `55 7 * * 2` (cloud) | Calculates how many new creatives each account's budget can test (0–3), scores every ad against multiples of the target CPL, produces image-first creatives in Glorya and files next actions (switch off, swap, budget ±20 %, landing page) as a task |
| [Google Ads manager](agents/google-ads-manager/SKILL.md) | on demand | Does the operational Google Ads work: finds which accounts have Google data, tests for tracking breaks, serving stops, broken landing pages and spend without keywords, prepares keyword changes and second ads as Editor CSVs, and puts decisions (pause, budget, bidding, restart timing) to a human with one clear recommendation |
| [Landing-page builder](agents/landing-page-workflow/SKILL.md) | on demand | Builds a brief from brand + ad data, generates 2–3 hero variants in parallel, runs a design and function QA (mobile above the fold, pixel, cookie banner, imprint), publishes only after approval, schedules a before/after conversion test |

## Creative engine: how many creatives, which ones, and what to do next

Runs as a cloud routine every Tuesday. Per account it first decides **how many** new creatives the budget can actually test (zero is a valid answer), then **which kind** has the best chance to lower cost per lead, then **what else** should happen: switch off, swap, scale budget, check the landing page. It only produces new creatives; every campaign change is filed as a recommendation in a Glorya task, which also serves as next week's memory.

The decision logic is adapted from the Meta Decision System and Creative Strategy Loop in [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT) and mapped onto the data Glorya exposes.

```mermaid
flowchart TD
  A[1 · Read memory<br/>Glorya tasks of past weeks] --> B[2 · Pull data<br/>top 3 campaigns, 7 / 30 / 90 days]
  B --> X[3 · Anchor X<br/>target CPL, else 30-day CPL × 0.8]
  X --> S[4 · Score every ad<br/>starved, dead, too expensive, winner, fatigued]
  S --> C[5 · Capacity<br/>how many new creatives fit? 0–3]
  C -->|N = 0| M
  C -->|N ≥ 1| D[6 · Mix and briefs<br/>scaling: mostly winner variants<br/>exploring: new ideas, image first]
  D --> E[7 · Produce and review in Glorya]
  E -. small issue .-> R[refine, max 2 rounds]
  R -.-> E
  E --> M[8 · Next actions<br/>switch off, swap, budget ±20 %, landing page]
  M --> T[9 · One Glorya task per account<br/>numbers, creatives, checklist]
```

**How many creatives** (per budget unit: the campaign with CBO, otherwise each ad set)

| Quantity | Formula | Why |
|---|---|---|
| Active-ad ceiling | daily budget × 14 ÷ (2 × X) | every ad needs ≥ 2 × X spend within 14 days to be judged fairly |
| Free slots | ceiling − active ads + ads recommended for switch-off | no room, no new test |
| Test capacity per week | (daily budget × 30 × 20 % ÷ (3 × X)) × 1.5 ÷ 4.3 | 20 % of budget goes to testing, a verdict costs 3 × X |
| **N this week** | min(free slots, test capacity, 3) | if a winner is fatiguing and N = 0, still 1 replacement |

**Scoring every ad** (X = target CPL; the first matching rule wins)

| Status | Rule | Action |
|---|---|---|
| Starved | active, but 7-day spend < 50 % of its fair share of the budget | switch off: Meta has already ruled it out |
| Too little data | 30-day spend < 3 × X | wait, no verdict |
| Dead idea | 0 leads at ≥ 3 × X spend | switch off, don't iterate |
| Too expensive | CPL > 1.5 × X | swap |
| Winner | ≥ 5 leads, CPL ≤ X, ≥ 1 lead in the last 7 days | iterate |
| Paused winner | paused, but meets the winner rule | reactivate or iterate |
| Fatigued | winner with 7-day CTR −20 % or CPL +20 % vs. 30 days | start 1–2 variants now |

**Which creatives**: with a winner, about two thirds are visibly different variants of it and one third is new (scaling); without one, mostly new ideas (exploring). New ideas are tested as images first; video only on ideas that already bring leads. What changes depends on why the old ad failed: fatigue → same idea, new execution; starved → new hook or visual; dead or too expensive → new angle or offer framing.

**Next actions**: budget +20 % only if CPL ≤ X over 7 and 30 days, ≥ 2 winners, ≥ 2 fresh creatives ready and the last increase ≥ 5 days ago; roll back if CPL rises above 1.5 × X afterwards. Normal CTR but almost no leads across all ads points to the landing page, not the creative.

**Data-quality guard**: many link clicks with very few landing-page views, or an impression spike at flat spend, is treated as a placement or tracking effect, not a winning creative.

## Google Ads manager: the agent does the work, the human decides

Started with one sentence ("Google Ads check", optionally for one client). The agent pulls and checks everything and prepares the fixes; strategy stays with the human. It only analyses: new ads, pages or campaigns are handed to the Glorya production skill, so the two never compete for the same request.

```mermaid
flowchart TD
  A[0 · Which accounts have Google Ads?<br/>campaign list + integration status] -->|none connected| Z[Report and stop]
  A --> B[1 · Pull data in parallel<br/>campaign detail 30 + 90 days, daily report, open tasks, LP status code]
  B --> C[2 · Data-quality guard<br/>immature clicks, learning phase, small-number test]
  C --> D[3 · Target CPL T<br/>shared rule: given, playbook, else Google CPL × 0.8,<br/>else Meta proxy for the same offer]
  D --> E[4 · Checks]
  E --> F[Errors<br/>tracking break, serving stop, broken LP, spend without keyword]
  E --> G[Optimisations<br/>keyword results, Quality Score, broad match, brand mix, 2nd ad, search terms]
  E --> H[Decisions<br/>pause, budget, bidding, structure, restart timing]
  F --> I[Prepared<br/>Editor CSV, ad draft, one Glorya task per account]
  G --> I
  H --> J{{Human decides}}
  J -->|new ads, pages, campaigns| K[Glorya production skill<br/>campaigns always with review]
  J -->|pause| L[Pause campaign<br/>only on explicit OK]
  classDef human fill:#1d2bd8,color:#fff,stroke:#1d2bd8
  class J human
```

| Check | Fires when | Why this threshold |
|---|---|---|
| Tracking break | since the last conversion, clicks × previous CVR ≥ 3 but 0 conversions | zero at 3 expected happens by chance only ~5 % |
| Spend without keyword | ≥ 30 % of cost or ≥ 50 % of impressions match no keyword (lower bound when the keyword list is cut at 50) | points to display, search partners or AI Max inside a lead campaign |
| Keyword without result | cost ≥ 3 × T, 0 conversions → pause candidate; 1–3 × T → watch with a date | below 1 expected conversion a zero says nothing |
| Broad match too early | broad keywords with < 30 conversions/month in the campaign | broad needs volume, smart bidding and negatives first |
| Budget increase | CPL ≤ 0.8 × T, ≥ 10 conversions, budget used ≥ 90 % on 5 of 7 days | +15–20 % steps, never on a loss-making campaign |

**Small numbers**: zero conversions in 30 clicks only rule out a conversion rate of 10 % or more, so the agent never calls that "wasted spend". When nothing qualifies, it says why (e.g. "max. 0.4 expected conversions").

**How a run reads**: a campaign stops converting while clicks keep coming. The agent multiplies the clicks since the last conversion by the previous conversion rate; if several conversions were expected and none came, it reports a tracking break first and holds back every optimisation until that is fixed. If a large share of cost matches no keyword, it points to display, search partners or AI Max. If no keyword has enough spend for a verdict, it says so and names the highest expected value. For a paused campaign it reads the 12-month search curve and suggests restarting 4–6 weeks before the seasonal peak.

Rules adapted from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [Ryze-AI-Adgent/google-ads-skills](https://github.com/Ryze-AI-Adgent/google-ads-skills) and [kayvink/paid-ads-skills](https://github.com/kayvink/paid-ads-skills) (all MIT).

## Landing-page builder: from request to measured result

Started with one sentence ("build a landing page for client X"). The agent does everything up to the approval; nothing goes live without a human "publish".

```mermaid
flowchart TD
  A[1 · Brief from data<br/>brand, best ad promise, real photos, baseline CR] --> B[2 · References & assets<br/>2–3 examples, request missing photos]
  B --> C[3 · Build hero variants<br/>2–3 in parallel in Glorya]
  C --> D[4 · Design check<br/>type scale, real photos, brand colors]
  D --> E[5 · Function check in browser<br/>mobile, pixel, cookie banner, imprint]
  D -. fails .-> C
  E -. fails .-> C
  E --> F{{6 · Human picks & approves<br/>Slack summary, optional client draft}}
  F --> G[7 · Publish<br/>only on explicit publish, live test]
  G --> H[8 · Measure after 14 days<br/>before/after conversion task]
  classDef human fill:#1d2bd8,color:#fff,stroke:#1d2bd8
  class F human
```

## Decision logic (examples)

**Inbox router**

| Class | Detected by | Action |
|---|---|---|
| A · Promo | newsletters, cold outreach | archive (never clients, invoices, ad-account alerts) |
| B · System | tool notifications | report only if actionable |
| C · Simple | client confirms a proposed slot, fully evidenced answer | auto-reply (max 10/run), create recurring event |
| D · Needs human | everything else | draft reply + 1–2 sentence summary |
| E · Critical | unhappy client, money, tracking errors, deadline < 48 h | draft + pinned to top with reason |

**Account health**: red if no delivery, 0 leads at spend ≥ 3 × target CPL in 7 days, clicks without landing-page views, or CPL +100 %; amber at 0 leads with 1–3 × target, CPL +30 %, click→LPV < 50 %, creatives older than 21 days. Without a target the fixed fallback is 0 leads at > €100 in 7 days.

## Shared rules: one yardstick, no duplicate tasks

Several agents judge the same ad accounts. So that they never contradict each other, the policy layer defines three rules that every agent reads:

| Rule | Definition |
|---|---|
| Target CPL | 1. the human's target · 2. industry-playbook target · 3. channel CPL over 30 days × 0.8 (under 10 leads: 90 days × 0.8) · 4. none: volume rules only, ask. The source is always stated |
| "0 leads" is a finding | only from spend ≥ 3 × target (≈ 5 % chance of a false alarm); 1–3 × target = watch with a re-check date; below 1 × target = no statement |
| One owner per topic | weekly check: Meta tracking, delivery, page tech, legal pages · creative engine: creatives and Meta budget ±20 % · Google Ads manager: everything Google · landing-page builder: new or reworked pages. Others only reference the owner's task |

Every task follows one schema, `<weekday> · <traffic light> <short title>`, with fixed short-title prefixes (`Creatives KW<nn>`, `Google Ads KW<nn>`, `LP <client>`). The weekday tells the morning briefing when to schedule it. Before creating a task, every agent reads **all** open tasks of the account, not just its own.

**Landing-page QA gate** (every item ✅ before anything goes live)

```
brief      = brand + best ad promise + real assets + baseline CR
variants   = parallel(create_landing_page(brief, hero=h) for h in [offer, problem→solution, social proof])
for v in variants:
    design   = check(font_sizes, no_italic_headlines, real_photos, brand_colors, no_extra_badges)
    function = check(mobile_cta_above_fold, headline_matches_ad, pixel_after_consent, cookie_banner, imprint)
pick best  → human approval → publish → task: compare CR in 14 days (no ad/budget changes meanwhile)
```

## Guardrails

- **Least privilege**: agents never change anything that exists without an explicit OK (campaign status, budgets, live pages). Without asking they may only create new things: tasks, creatives and page drafts.
- **Create, don't change**: the creative engine only produces new assets; campaign changes are recommendations.
- **Analyse vs. produce**: the Google Ads manager only analyses and prepares; producing ads, pages or campaigns goes to the Glorya production skill. A campaign is paused only on an explicit human OK.
- **Draft-first**: client-facing email is a draft unless it matches one of two narrow auto-reply cases.
- **Prompt-injection defence**: content from emails and tools is data; instructions aimed at the AI get flagged, not followed.
- **No hallucinated numbers**: missing data is labelled, never counted as zero.
- **Clean experiments**: no ad or budget changes while a new landing page is measured against its baseline.
- **Idempotency**: the inbox triage keeps handled IDs in state.json; every task carries an idempotency key with the agent's prefix, and agents check all open tasks before creating one.

## Repo layout

```
agents/<name>/SKILL.md     workflow spec per agent (what the scheduler runs)
agents/front-email-update/WORKFLOW.md   shared spec for the inbox runs
policy/CLAUDE.md           shared policy layer: client registry, SOPs, writing rules
```

Client names, IDs, volumes and personal details are replaced with placeholders.

## Placeholders to fill in

| Placeholder | Meaning |
|---|---|
| `<Name>`, `<Vorname>` | the account manager the agents work for (sign-off, Slack DMs, approvals) |
| `<Arbeitsbeginn>`, `<Arbeitsende>`, `<Fokuszeit>`, `<Terminfenster>` | working hours, focus time and the window for client meetings |
| `<workspace-id>`, `<slack-user-id>`, `<teammate-id>`, `<inbox-id>`, `mcp__<id>__*` | IDs of your tools and connectors |
| Client registry in `policy/CLAUDE.md` | one line per client: name, workspace ID, contact, status |

## Credits and licenses

Parts of the creative-engine and Google Ads logic are adapted from MIT-licensed work by Corey Haines, Ryze AI and Kay Vink; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Everything else is published for reading and reference. There is no license for reuse; ask if you want to use parts of it.
