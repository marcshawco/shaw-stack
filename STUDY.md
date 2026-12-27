# Reference-stack study — Dec 25, 2026
What the five reference stacks do in their documentation, and the exact pattern
SHAW STACK takes from each. Read by Talia at Marc's direction before drafting SKILL.md.

**Full credit:** SHAW STACK's documentation structure was studied from the five
works below, with gratitude. Patterns and ideas only; no text, code, or wording was
copied from any of them. Each creator keeps all rights in their own work under
their own license.

1. **tstack** by Theo Browne (t3dotgg) — https://github.com/t3dotgg/tstack (MIT)
2. **llm-wiki** idea file by Andrej Karpathy — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
3. **skills** by Matt Pocock — https://github.com/mattpocock/skills (MIT)
4. **pstack** by poteto, in Cursor's plugins collection — https://github.com/cursor/plugins
5. **gstack** by Garry Tan — https://github.com/garrytan/gstack (MIT)

## 1. t3dotgg/tstack (Theo) — MIT — https://github.com/t3dotgg/tstack
- README is one table: Skill | Say | What it does. The trigger phrase IS the product;
  each skill gets exactly one line.
- Skills live as separate folders and compose: the README names which skills call
  which others (full-send uses sol-loop, file-pr, babysit-pr).
- Install is two commands (clone, copy). Requirements are listed up front.
- "Make them yours": personal settings live in the user's CLAUDE.md/AGENTS.md, NOT
  in the skill, so skills update without wiping personal config.
TAKE FOR SHAW STACK: trigger table up top; keep all personal config (waking hours,
calendar choice, voice) OUT of the skill and in the user's own agent files.

## 2. Karpathy llm-wiki gist — idea file pattern — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- The whole doc is designed to be copy-pasted to your own agent; the agent builds
  the specifics in collaboration with the user. Intentionally abstract and modular:
  "pick what's useful, ignore what isn't."
- Structure: core idea -> architecture (layers) -> operations named as VERBS
  (Ingest / Query / Lint) -> indexing/logging -> tips.
- Knowledge compounds: good answers get filed back, not lost in chat history.
TAKE FOR SHAW STACK: a single-file SKILL.md in this idea-file style is a legitimate
distribution format (and matches Skill Harbor's copy-paste install). Name every
command as a verb-phrase trigger; structure = idea, then operations, then setup.

## 3. mattpocock/skills — MIT (357K stars) — https://github.com/mattpocock/skills
- Skills are "small, easy to adapt, and composable"; they deliberately do NOT own
  the whole process or take away user control.
- Hard split: USER-invoked skills (only fire when typed; they orchestrate) vs
  MODEL-invoked skills (agent may reach for them automatically). A user-invoked
  skill may call model-invoked ones, never another user-invoked one.
- A /setup skill runs once and asks the user's preferences (tracker, labels, doc
  locations), storing them outside the skills.
- A shared language / glossary is a headline feature: one word for one concept
  cuts verbosity and token spend session after session. That is literally
  ShawStack's thesis, with market proof.
- README sells by FAILURE MODES first ("The agent didn't do what I want", "The
  agent is way too verbose"), each mapped to the skill that fixes it.
- Versioned like software: CHANGELOG.md, releases, pinned-commit installs.
TAKE FOR SHAW STACK: mark every command USER-invoked only; add a one-time setup
step (waking hours, calendar, voice-note capability); open the README with the
failure modes each command kills; keep a CHANGELOG and version number.

## 4. cursor/plugins pstack (poteto) — Cursor plugin — https://github.com/cursor/plugins
- ONE main entry skill (/poteto-mode) routes to 22 playbooks; the user learns one
  word and the mode skill runs the situational skills for them. A help skill
  (/poteto-help) exists purely for "which skill fits my situation?"
- The all-skills table's column is "use it when" — a situation, not a feature list.
- When a playbook fires, its steps are copied VERBATIM into a todo list. A command
  is a pre-written step list, not a slogan.
- Setup skill writes the user's model choices to a config file the user owns.
- README shows realistic example utterances in code blocks ("i'm going to bed.
  land the stack even if ci flakes...") — that example is Godspeed in the wild.
TAKE FOR SHAW STACK: add a "use it when" column; expand every command definition
into concrete steps the agent executes on hearing it; include 2-3 real example
utterances per command in the README.

## 5. garrytan/gstack (Garry Tan) — MIT (145K stars) — https://github.com/garrytan/gstack
- Evidence culture: evals published with wins AND losses, on the record; "We delete
  what loses." Claims stay honest or the skill gets cut.
- Install is one sentence to your agent: "Install gstack from <url>."
- "Start with three skills" — the README onboards with a trio, not the full shelf,
  then shows ONE end-to-end example session transcript as the workflow loop.
- A guard checks commands and asks before destructive ones — the safety boundary
  is a feature, stated plainly.
- Ships VERSION, CHANGELOG.md, ETHOS.md, TODOS.md alongside SKILL.md.
TAKE FOR SHAW STACK: README opens with a starter trio (Full Send, Catch Up, ADHD
Mode) and one example session; Omega Alpha's boundary (never suspends payment
approvals / credential security) is stated as a feature, not fine print; no
performance claims we have not measured.

## Design decisions locked for the SHAW STACK SKILL.md draft
1. One file, idea-file style (Karpathy), with tstack's trigger table at the top.
2. Every command: trigger phrase, "use it when", definition in Marc's words, then
   the concrete steps the agent runs. No Marc-specific or hardware-specific text.
3. All commands are user-invoked only (Pocock). Personal settings live in a
   one-time setup section that writes to the user's own agent files (tstack style).
4. Credits section: Catch Up inspired by tstack (MIT), rewritten, credited.
   Everything else is Marc's coinage, Nov 30 - Dec 25, 2026.
5. README: failure modes first (Pocock), starter trio + one example session
   (gstack), referral links at packaging time (Marc's Dec 23 idea).
