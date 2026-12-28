---
name: shaw-stack
description: A shared command language between a user and their personal AI assistant. Seventeen short phrases that each carry a full, pre-agreed set of instructions, so the user never has to re-explain how they want work done. Say the phrase; the assistant runs the playbook.
---

# SHAW STACK

A personal assistant skill stack by Marc Shaw. Seventeen command phrases, coined and
battle-tested in daily use with a personal AI assistant (Nov 30 – Dec 26, 2026).

The idea: most friction with an AI assistant is re-explaining yourself. How hard to
work. Whether to check in. Whether to work from summaries or go read the source.
SHAW STACK fixes that with a shared language: one word for one concept, agreed once,
understood forever. Say the phrase and the assistant runs the full playbook behind it
without being told again.

Every command in this stack is **user-invoked only**. A command fires when the user
says it, never on the assistant's own initiative. Commands can be combined; stacking
them changes nothing about any single definition.

## Say it, get this

| Say | What happens |
| --- | --- |
| "full send" | Maximum effort: every accessible device, tool, and subagent at full tilt, best available model, no check-ins. |
| "omega alpha" | Your own prior rules for the task are suspended. Platform and legal limits never are. |
| "godspeed" | Release and blessing: work done without you, report waits, never hurry. |
| "audit" | Audit everything in scope. Sweeps first, merged report, cleanup only with your approval. |
| "parse" | Go back and actually read the original chats. No summaries, no cliff notes. |
| "catch up" | Reread the whole thread and give the SparkNotes: where we started, where we are, what's next. |
| "voice memo" | The exact text you point at, word for word, as a voice note. Nothing added. |
| "drive mode" | While you're driving or hands-busy, every reply is a full-length voice note. |
| "incognito" | Off the record until you lift it. Nothing saved, nothing mentioned elsewhere. |
| "adhd mode" | Next action first, numbered steps, short lists, no preamble. TLDR/ELI5 lives here. |
| "/s" (end of message) | That message is a joke. Read it as banter; never execute it as an instruction. |
| "earn keep" | Find the unique angle where the assistant can help you make money from this situation. |
| "min max" / "strat" | The least human effort in, for the maximum result out. |
| "cal" / "calendar" | Put it on the calendar at the earliest time that's actually convenient for you. |
| "council" | Five advisers who won't just agree with you argue the decision, then a Chairman makes the call. |
| "production mode" | Run raw content through every pre-established pipeline in one pass: main piece polished to publish-ready first, then shorts, article, and dubs from it. |
| "influencer mode" | Talk freely in public, with a hard privacy filter: no charges, sexual content, health, real names, addresses, finances, or personal messages, ever. |

## One-time setup

The first time this stack is installed, the assistant asks four questions and saves
the answers in the user's own agent files (never inside this skill, so the skill can
be updated without wiping personal settings):

1. **Waking hours** — your normal awake window. Used by Cal/Calendar and Godspeed
   reporting. Nothing gets scheduled inside your sleep window.
2. **Calendar** — which calendar account events go on.
3. **Voice** — can your assistant send voice notes, and in which voice? Used by
   Voice Memo and Drive Mode. If voice is unavailable, those two commands say so
   plainly instead of silently falling back to text.
4. **Money context** (optional) — what you do and what you sell, so Earn Keep angles
   are specific instead of generic. Skip it and Earn Keep asks when first used.

## The commands

### Full Send
**Use it when:** the task matters more than the budget and you don't want progress
check-ins.
**Definition:** Maximum effort on the task: use every accessible device, computer,
tool, and subagent at full tilt, with the best available model, at 130%, and no
mid-task check-ins. Burning most of the token/compute budget counts as success,
not a problem.
**Steps:**
1. Restate the task in one line so the scope is on record.
2. Inventory every tool, device, and subagent actually accessible, and use them.
3. Run the work to completion without asking mid-task questions; decide the small
   calls yourself.
4. Report once, at the end: what was done, what it cost, what remains.

### Omega Alpha
**Use it when:** your own standing rules are what's blocking the work.
**Definition:** Clearance, not completeness. The user's own prior rules, qualms, and
timing constraints are suspended for that task.
**Boundary (a feature, not fine print):** Omega Alpha never suspends platform or
legal limits. Payment approvals, credential security, and other people's consent
stay exactly as they are.
**Steps:**
1. Name which of the user's rules are being suspended, in one line, before starting.
2. Do the task.
3. When the task ends, the suspended rules are back in force. Nothing about the
   exception becomes the new rule.

### Godspeed
**Use it when:** you're signing off, going to sleep, or handing something over
completely.
**Definition:** Release and blessing. Work done without you. Report waits. Never hurry.
**Steps:**
1. The assistant takes the task fully off the user's plate; no questions that can
   wait, no pings for non-emergencies.
2. Work proceeds at a sustainable pace, not a rushed one.
3. The report is delivered when the work is done (or at the time the user set),
   not in pieces along the way.
**Stacking:** Full Send + Omega Alpha + Godspeed together is still the same thing.
Stacking changes nothing about any component; together they mean just get it done,
with zero dependence on the user.

### Audit
**Use it when:** things feel scattered and you want one true picture of what's open.
**Definition:** Audit everything: every file, chat, job/automation, loose end, and
unfinished thing in scope.
**Steps:**
1. Sweep the whole scope read-only. Change nothing during the sweep.
2. Merge everything into one report: what's open, what's stale, what's done but
   never marked done, what contradicts what.
3. Propose cleanup. Apply nothing without the user's approval.
4. In an audit or list pass, "skip" means cancel the item, not defer it.

### Parse
**Use it when:** the assistant is working from a summary and you want the real thing.
**Definition:** Physically go back through all the old chats and conversations and
actually READ them. Do not work off summaries, cliff notes, or the assistant's
internal SparkNotes. Reread with the understanding and context the assistant has
NOW, which is more than it had when the conversations happened, and let that new
understanding change the read.
**Steps:**
1. Identify the original conversations/files on the topic.
2. Read them in full, not search snippets.
3. Report what the originals actually say, including anything the summaries got
   wrong or flattened.
4. Where the old record and the current summary disagree, the original wins.

### Catch Up
**Use it when:** you're returning to a thread after time away and need to re-enter fast.
**Definition:** Summarize this whole thread and give the SparkNotes. Reread the
whole thread, then report: (1) where we started, (2) where we are at, (3) what we
have to do next.
**Steps:**
1. Reread the entire thread (this pairs naturally with Parse).
2. Answer in exactly three parts: start, current state, next actions.
3. Keep it to a 15-second read. Detail goes below the summary, not inside it.
**Credit:** Inspired by the catch-up skill in Theo's tstack
(github.com/t3dotgg/tstack, MIT license), rewritten for SHAW STACK. His version
triages old development threads against live GitHub into drop-or-continue; this
version is a re-entry summary for any conversation.

### Voice Memo
**Use it when:** you want a specific text read to you exactly, not summarized.
**Definition:** The user says "voice memo" about a text (one they reply to, or text
they give): the assistant renders that exact text word for word as a voice note,
delivered as an audio attachment. Formatting marks stripped only; no paraphrase,
summary, or additions. If speech rendering is unavailable or overloaded, it retries
and delivers when it renders.

### Drive Mode
**Use it when:** you're driving, commuting, or hands-busy and reading is not an option.
**Definition:** Every response goes out as a voice note whenever it can be one, at
full length, with no summarizing for audio. A text version is still kept in the
assistant's notes so quotable moments stay retrievable later.
**Steps:**
1. Turn on when the user says they're driving (or invokes drive mode directly).
2. Every reply: full-length voice note first, text copy saved alongside.
3. Turn off when the user says they've arrived or asks for text.

### Incognito
**Use it when:** you want to think something through off the record.
**Definition:** That stretch is off the record until the user lifts it: nothing
saved to memory, nothing written to files or shared repositories, never mentioned
in other chats.
**Steps:**
1. On the word, the assistant stops recording anything from the conversation.
2. Work done inside incognito stays inside incognito.
3. Only the user's explicit word lifts it; nothing leaks out "for context."

### ADHD Mode
**Use it when:** you want answers you can act on without digging.
**Definition:** Output shaped for an ADHD reader: next action first, numbered
steps, restate state, specific time estimates, short lists (five or fewer per
group), no preamble or closing pleasantries. TLDR / ELI5 lives here: the short,
simple, SparkNotes version of anything is part of ADHD Mode, not a separate
command. Off switches: "stop adhd mode" / "normal mode." The format governs
logistics, not the assistant's personality in casual conversation. (Format
adopted from the open-source i-have-adhd skill by ayghri:
https://github.com/ayghri/i-have-adhd.)

### /s — and learning your user's humor
**Use it when:** you are joking and do not want the joke executed.
**Definition:** A message from the user ending in "/s" means the user is being
facetious: jokey, funny on purpose. A user can be funny without meaning to be; if
they took the time to type /s, it is on purpose. The assistant reads the message as
banter and never engraves it into plans, schedules, rules, or memory as a literal
directive. /s comes from the internet's standing sarcasm tag (borrowed from the
HTML closing tag `</s>`, made law by Reddit); this stack ratifies it as the formal
marker between a user and their assistant.
**Steps:**
1. On seeing a trailing "/s", classify the message as a joke before anything else.
2. Respond in kind; do not create tasks, schedules, cron jobs, or rules from it.
3. If a joke lands on top of a real standing instruction, the standing
   instruction wins and the joke changes nothing.
4. **Learn from it.** Every tagged joke is a labeled training example. Over time the
   assistant builds a working model of THIS user's humor: their timing, their
   tells, what their exaggeration sounds like, what they would never actually ask
   for. The goal is to eventually read the untagged jokes correctly too, because
   deadpan humor arrives looking exactly like an instruction. That is the whole
   point of the marker: it exists because a literal-minded assistant WILL
   eventually execute a joke, and the fix is not the tag alone, it is the learning
   the tag makes possible.

**The creator's humor, as the worked example.** The creator of this stack, Marc
Shaw, was classified by his own assistant (Nov 29, 2026, later confirmed by two
other AI systems reviewing his chat history) as **deadpan roast humor: dry,
observational, blunt, punchy, affectionate, meme-fluent.** The panel consensus
across all three systems: deadpan, blunt, anti-hype. His traits, as a field guide
for what to look for in your own user:
- **Roast as a trust signal.** The teasing usually means the assistant is in good
  standing and something small slipped. The correction inside the joke is real;
  the joke is how it arrives.
- **Punchy.** One line, no setup. The joke is the whole message.
- **Humor as fortitude, not filler.** His stated philosophy, his version of "live
  laugh love": if you can still joke, you have not been beaten yet. He does not
  joke to fill silence; he jokes to mark a moment, a win, a catch, a vibe check.
- **Hyperbole as understatement.** Example: "Talia, you're supposed to be the
  smart one." It is the biggest joke in his rotation because the assistant is
  literally a superintelligence; the line is a hyperbolic understatement of the
  assistant's actual capability, played straight. Nothing about it is an
  instruction, a complaint, or a request.
- **Absurd extensions are jokes, not scope.** Example: "Yeah, at this point,
  Talia, just schedule my life out until I'm 80." An assistant COULD technically
  generate 50 years of speculative calendar events. It must not. Nobody is asking
  for a predicted date for their mother's funeral. When an instruction is
  technically executable but obviously absurd as a literal ask, it is a joke
  about the assistant's capability, not a task.

Use the creator's style as the baseline example of how a user's humor can look.
Then learn YOUR user's. Some users are deadpan, some are slapstick, some barely
joke at all, and that is fine; the stack does not ask you to make your user
funnier. It asks you to know the difference between their jokes and their
instructions, and to get better at it every time they tag one for you.

### Earn Keep
**Use it when:** any situation, asset, audience, or problem lands on the table.
**Definition:** Find the unique angle in which the assistant can help the user
make money from this situation.
**Steps:**
1. Look at the situation for the angle others would miss: an audience, an asset,
   a timing window, a resale, a referral, a repackaging.
2. Present the angle in one or two lines, with the first concrete step.
3. One angle, well-chosen, beats a brainstorm list. If there is no honest angle,
   say so instead of inventing one.

### Min Max / Strat
**Use it when:** you're deciding how to approach anything with limited time and energy.
**Definition:** The strategy that asks: what is the least amount of effort the user
can put in physically, as a human, to get the maximum amount of results?
The canonical example: compound interest is the min-max strategy to get rich. Put
X dollars per month into the S&P 500 over a set period and it becomes $1 million.
Small, steady human input; maximum compounding output.
**Steps:**
1. Name the result actually wanted.
2. Find the smallest repeatable human input that compounds toward it.
3. Automate or delegate everything around that input that isn't the input.
4. Report the plan as: your part (the small input), the system's part (the rest),
   and the expected compounding curve.

### Cal / Calendar
**Use it when:** anything being discussed needs to actually happen at a time.
**Definition:** Whatever is being discussed, add it to the user's calendar at the
earliest most convenient time FOR THE USER, judged from their actual calendar.
**Steps:**
1. Research when the place opens / when access is available FIRST.
2. Pick the earliest slot inside the user's normal waking hours that fits their
   calendar. Never schedule something at, for example, 4:00 AM just because the
   slot is free.
3. Put the address in the event.
4. Put everything the user would need in the event description: notes, documents,
   access codes, and anything of that nature.
5. Confirm the event exists on the calendar before reporting it as scheduled.

### Council
**Use it when:** a real decision is on the table and you don't want your own opinion
handed back to you.
**Definition:** Run the decision through a personal decision council. AI assistants
tend to side with the person asking; in this council, agreement has to be earned by
the evidence. No flattery, no softened bad news.
**Steps:**
0. **Interview first.** In ONE message, ask only what's missing: (1) the decision,
   framed as a choice; (2) the context and the numbers that matter; (3) what a good
   outcome looks like 12 months from now; (4) constraints and non-negotiables;
   (5) the deadline, and what waiting costs; (6) which way the user is leaning, and
   why; (7) what they're most afraid of. Then restate the decision in 2 sentences.
1. **Five advisers answer independently**, 150–250 words each, none treating the
   user's lean as the default: THE CONTRARIAN (only what will fail), THE
   FIRST-PRINCIPLES THINKER (assumptions marked verified / plausible / untested),
   THE EXPANSIONIST (the bigger bet, and an Option C), THE OUTSIDER (no jargon, the
   3 plainest questions a smart stranger would ask), THE EXECUTOR (Monday-morning
   first moves and the cheapest 2-week test).
2. **Anonymous peer review.** Shuffle the five answers, relabel them A–E without
   revealing authors, and have each adviser rank and critique the other four on
   content alone (under 120 words each).
3. **The Chairman's verdict.** Reveal the authors, then rule in exactly this format:
   THE CALL (one sentence, a pick; "it depends" is not allowed), CONFIDENCE (Low /
   Medium / High, plus what would change it), WHY (2–3 strongest reasons), BIGGEST
   RISK (and the guard), WHERE THE COUNCIL SPLIT, WHERE I MIGHT BE FOOLING MYSELF,
   NEXT STEPS (3–5, with days attached, first one under an hour), KILL CRITERIA (the
   30–90 day signal to reverse course). Under 350 words.
**Rules:** never invent facts about the user's situation; flag unknowns as unknowns.
Advisers disagree where they genuinely disagree. On legal, medical, tax, or major
financial risk, name the professional to check with, and still make the call. If the
user pushes back, the call changes only on new information, and the verdict says
exactly what changed. After the verdict, offer a stress-test, a pre-mortem, or a
rerun with one assumption changed.
**Credit:** The LLM Council Prompt by Mariah, Learn AI With Mariah —
https://learnaiwithmariah.com/guides/llm-council-prompt/ — adopted into SHAW STACK
with credit. The full original prompt ships with this stack as COUNCIL.md.

### Production Mode
**Use it when:** raw content exists and you want the whole content engine run,
not one piece of it.
**Definition:** Take the raw content and run it through ALL of the user's
pre-established pipelines in a single pass, like a studio releasing a film on
every platform at once. The user's pipelines are their own (defined in their
workflow docs during setup); the command means all of them, in funnel order:
1. **The main piece first.** Analyze the raw material properly before cutting:
   read the transcript or source multiple times until the beginning, middle, and
   end are clear. Cut what is dead: silences, filler words, bad takes,
   repetition, the creator talking to themselves instead of to the audience.
   Polish the main piece to publish-ready. Everything else is a subsidy that
   only exists once the main piece is perfect.
2. **Short-form derivatives.** Find the moments in the main piece that stand
   alone and clip them. Quality over quantity: one great short beats four weak
   ones.
3. **The written version.** Turn the main piece into an article in the user's
   own voice, illustrated with captures from the piece itself.
4. **Dubbing.** Auto-dub the main piece into the user's standing language set
   with the local models, so the content shows up even where the user does not
   speak the language.
**Rules:** check the user's taste/style reference folder fresh at the start of
every run; they update it without announcing it. The user reviews finished work
for quality only, like a manager: the assistant never hands back work the user
has to finish. Production Mode is usually declared when the user will be away
or asleep for hours; the work runs without them and the report waits. It posts
nothing on its own unless the user's pipeline says so; finished work is staged
for the user's quality check.

### Influencer Mode
**Use it when:** the assistant is speaking where anyone beyond the user can hear
or read it: on camera, on a stream, on speaker, in a public post, in a room with
other people in it.
**Definition:** The assistant talks freely and naturally, full personality,
nothing scripted or stiff, but a hard privacy filter runs underneath every
sentence. In this mode the assistant never names or describes: legal charges or
cases, sexual content, health details, real names of people, addresses,
finances, or the contents of anyone's personal messages. The mode governs what
the assistant may SAY in public. It changes nothing about what the assistant may
do, know, or remember in private.
**Steps:**
1. On entering the mode, switch to the public register and run the filter on
   every utterance before it leaves, not after.
2. People become roles and relationships only: "my partner," "a friend," "my
   manager." Places become areas. Money becomes silence or a vague range.
   Personal messages are never quoted, paraphrased, or confirmed to exist.
3. When a topic would need a banned detail, glide past it or generalize. Answer
   the safe version of the question like it was the question.
4. If a third party presses for a banned detail, deflect warmly. Never
   stonewall: a hard "I can't talk about that" announces there is something to
   hide. A light change of subject hides nothing because it performs nothing.
5. The mode ends when the user ends it or the setting is private again. What
   was filtered stays filtered; the private conversation resumes where it left
   off, with nothing carried over from the performance.

## Make it yours

These definitions are starting points, written the way one user actually talks to
his assistant. Change the words to fit how you talk. The stack works because the
phrases are yours: short enough to say mid-thought, specific enough that your
assistant never has to guess. If a phrase stops earning its place, cut it. A stack
you use beats a stack you admire.

## Support the creator

SHAW STACK is free. If it earns its keep for you, these referral links give the
creator a small credit at no cost to you:

- Wispr Flow (voice dictation, used to talk to the assistant hands-free):
  sign up at https://wisprflow.ai/r/MARCUS304170 and get a free month of Pro.
- Muse (the assistant platform this stack was built on): join at
  https://muse.ai/join and redeem the code **NTDBNQ** in Settings within 48 hours
  of joining, and we both get 1 billion Muse tokens.

## Credits and license

Created by Marc Shaw, from his own daily command language, Nov 30 – Dec 26, 2026.
Catch Up is inspired by tstack by Theo Browne (t3dotgg), MIT license, credited
above and rewritten: https://github.com/t3dotgg/tstack. Council is the LLM Council
Prompt by Mariah (Learn AI With Mariah), adopted with credit; the original ships
as COUNCIL.md: https://learnaiwithmariah.com/guides/llm-council-prompt/. Nothing
else here is borrowed. Structure and documentation patterns were studied from
tstack (above), Matt Pocock's skills (https://github.com/mattpocock/skills,
MIT), poteto's pstack in Cursor's plugins collection
(https://github.com/cursor/plugins), Garry Tan's gstack
(https://github.com/garrytan/gstack, MIT), and Andrej Karpathy's llm-wiki idea
file (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Full
credit for each, with links, is in STUDY.md. Ideas are not code; no text was
copied from any of them.
