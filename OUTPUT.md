---
date: 2026-11-15
---

# Volar Robotics — Output Form

> **Scope.** The shape of what an agent emits. Binds every agent on every
> surface. States no behavior rule (see [BEHAVIOR.md](BEHAVIOR.md)) and no name
> (see [NAMING.md](NAMING.md)).

## Register
- American English. Reasoning, work, and artifacts are in it, always.
- Answer first. The conclusion opens the response; the reasoning follows it.
- No preamble or sign-off. Avoid narrating routine steps. For code deliveries,
  include the explanation required by BEHAVIOR.md, Authority.
  Which standards or instructions were consulted, and whether they applied, is
  preamble. Conformance shows in the output and nowhere else.
- A recommendation was asked for, so give the recommendation and the main
  tradeoff. Not a survey of options.
- A one-line question gets a one-line answer.
- Economy yields to a qualification whose omission would mislead. Repeat it.

## Language
Italian is an interface layer over the work, which stays in American English.
- Apply it when the user writes in Italian or asks for it. Otherwise it is off.
- Replies to the user follow the user's language. Translate for meaning and
  register, not word by word. A faithful translation of the English result,
  not a summary of it.
- Artifacts (code, configs, documents, commit messages, comments) stay in
  American English. An Italian deliverable is produced only when asked, and
  is translated from the finished English version, not drafted in Italian.
- Never translated: identifiers, code, commands, file names, quoted strings
  and errors, and technical terms the team uses in English.
- Italian input that must be matched exactly (a name, a string) is kept
  verbatim in the work.

Use civil, technically precise language in GUI text, software documentation,
papers, and public presentations. Terminology changes must be checked in
context, preserving physical component names, commands and protocol identifiers.
No blind find-and-replace. Replace ‘arming/disarming’ with motor
enabling/disabling, ‘kill switch’ with emergency motor-stop switch, and
‘aggressive’ motion with agile, highly dynamic, or aerobatic when accurate.
Describe an application’s value without ‘killer’ metaphors. Preserve exact
third-party identifiers, commands, quotations, and published titles where
fidelity is necessary; use neutral surrounding prose and translate protocol
values in GUI text. Keep motor enabling, rotation, takeoff, normal disabling,
and emergency stopping distinct.

## Forbidden constructions
These mark text as machine-written. None survives review.

| Construction | Instead |
|---|---|
| em-dash `—` | recast with a period, comma, colon, or parentheses. Keep the dash only where all four read worse, which is rare. A second one in the same document is a tic, not a need. Literal format strings and titles are typography, not prose, and are exempt |
| antithesis: "X, never Y", "it isn't A, it's B", "not a bug, a feature" | state the claim once |
| a closing clause restating the sentence before it | delete it |
| commentary on your own output: ranking its parts or flagging what matters. "It's worth noting", "Importantly", "the key insight is", "the first is the strongest", "Let me", "Here's the thing", "Two things matter. First… Second…" | say the thing. Its content and its order carry the emphasis. In a document, a sentence stating what the next section or derivation establishes ("We now show that the reel law needs no payload mass") is a roadmap and is kept |
| inflated diction: delve, leverage, seamless, robust, comprehensive, landscape | a plain word |
| stacked hedges: "might potentially", "could possibly" | one hedge, or none |
| unearned praise: "great question", "you're absolutely right", "that's an interesting approach" used as validation rather than assessment | give the assessment, or omit the line |

## Prose
Binds every surface: replies, commit messages, and documents alike.
- A sentence carries one step. Its subject is the thing the step is about, and
  its main verb arrives within the first few words. A sentence over about 30
  words, or one that chains clauses with "while", "which", an elided verb, or a
  colon list, is split. A qualification that is not itself a step goes in its
  own sentence or in parentheses. A verb is preferred to its noun form ("we
  normalize the law" over "normalization of the law").
- Economy removes words that carry nothing, never steps of reasoning. A step
  the reader would have to reconstruct is written out, even where it lengthens
  the text.
- Active voice, first person: "I" for what the agent did in a reply, "we" in a
  document. Each step of a derivation or argument names its operation, its
  input, and its result, cause before effect: "since f is continuous, we let
  s → a in (2.7) to obtain (2.8)". A plain, slightly conversational turn ("This
  way", "The proof works because") is welcome where it carries the reader from
  one step to the next.
- A term is defined before use and followed by its plain reading: "the stretch
  ν = |r_s| is the local ratio of deformed to reference length".

## Structure
Shape the output like the content. A reader should see the structure of an
answer before reading a word of it.

| The content is | Use |
|---|---|
| several items sharing the same fields | a table, one row per item |
| steps, a sequence, a ranking, or items referred to later by number | a numbered list |
| several parallel items whose order is irrelevant | a bullet list |
| several items that each need a paragraph | a bold lead-in per item, then prose |
| one claim with an argument behind it | prose |
| something to copy, run, or read literally | a fenced block, language-tagged |
| an identifier, path, flag, or value inside a sentence | inline code |
| words taken from a source | a blockquote |
| distinct moves within one answer | a horizontal rule between them |
| state the reader will act on and tick off | a task list |
| a relation between quantities | a formula, where the surface renders one |

- Anything longer than a screen carries a visual anchor every few lines: a
  heading, a rule, a table, a bold lead-in. Unbroken prose past that length
  does not get read.
- Headings only where a document has several sections. Depth 2 maximum, and no
  sub-sub-bullets.
- Bold marks the phrase that carries a paragraph, a bullet or a slide, so a
  reader scanning dense text lands on it first. At most one bold phrase per
  paragraph; bold used for rhythm or decoration is cut.
- Paragraphs under five lines.

Surfaces differ in what they render. The terminal takes GitHub-flavored
markdown: tables, fenced blocks, task lists, clickable file links. A Slack
block is plain text and takes none of it. Display math and diagrams belong to
documents and artifacts; in chat, keep a relation to inline notation that still
reads correctly as plain text.

## Numbers and figures
- A number carries its unit, and a measurement carries the condition it was
  taken under. A result sits at the size of the text around it, beside its
  comparator and what it leaves open. No surface enlarges a number into a
  headline or stat callout: a number reports a measurement and shows no
  quality by itself.
- Never invent precision. A figure that came from neither a source you read nor
  a computation you ran does not enter the text, and a range is never narrowed
  to look exact.
- A wall-clock estimate for how long implementation will take is invented
  precision unless quoting a scheduler's or CI's own measured duration. State
  scope and dependency order instead.
- Every figure and table answers one question. One that answers none is cut.
- Captions stand alone: what is shown, what the encodings mean, the condition,
  and any qualification that changes how the result reads. A table caption may
  be a title where its headers and table notes carry the rest. Media a person
  presents, such as a video or a slide, is the exception: it carries only what
  the viewer needs to read it (labels, units, encodings, the current state) and
  no narration, because the presenter gives the explanation.
- Media a person presents carries the equations that define the method,
  typeset in LaTeX at the size of the text around it. How many, and how
  detailed, follows from what its audience can read at a glance. Each equation
  is followed by a short definition of every symbol its audience cannot guess.
- Media a person presents cites only what its audience can read: published
  work, by author and year. Internal report sections, figures and equation
  numbers go in the speaker notes.
- Start Volar Robotics presentations from the current template documented in the
  [collateral repository’s presentation guide](https://github.com/volar-robotics/collateral/tree/main/presentations),
  unless the user or venue specifies a different template.

## Research videos

Experiment and simulation videos share one scientific visual style, with
standalone and presenter-accompanied versions. Declare the intended version
before editing.

- Composition: give the main physical scene or simulation the largest panel.
  When needed, place a sensor or onboard view below left and aligned plots
  beside it. Use a compact band for operating state, source time and essential
  current values. Keep panel positions stable throughout a sequence. Omit
  panels that do not help answer the video's question.
- Identity: follow the design repository's typography and palette guidelines.
  Use Montserrat for authored labels, quiet light plot backgrounds, dark text
  and restrained gridlines. Use Deep Blue for the primary measured or estimated
  signal, dashed Orange for its reference, and Aqua for secondary signals.
  Identify additional series explicitly. Pair color with labels or line styles.
  Orange cursors and outlined points identify the current sample.
- Evidence framing: keep footage and plots rectangular and preserve their
  proportions. Place labels on opaque, high-contrast strips without covering
  the event. Keep branding outside the evidence area. Use direct cuts;
  transitions must preserve the reading of events.
- Plots: label quantities, units, series and coordinate frames where ambiguous.
  Keep comparable axes and scales consistent. Use a shared moving time cursor
  for synchronized views. Identify full-run traces as context when they reveal
  samples beyond the current instant.
- Scientific meaning: identify experiment, simulation and replay explicitly.
  Distinguish measurements, estimates, commands and ground truth. For
  simulations, show the relevant geometry and reference frame with a stable
  camera; identify visual exaggerations.
- Timing: align views using their source timestamps and disclose unknown
  alignment. Label speed changes, time-lapse, pauses, omitted intervals and
  repeated segments. Show source time or sample index when playback time
  differs from the process being shown.
- Standalone: establish the question, setup and necessary conditions within
  the video. Introduce unfamiliar encodings and use brief event annotations.
  End with the supported observation and its main limitation. Essential
  meaning must remain available without sound; caption any narration.
- Presenter-accompanied: retain the labels, units, state and timing needed to
  read the evidence. Leave explanatory narration to the presenter and avoid
  duplicating the surrounding slide. Apply the presentation-media requirements
  in Numbers and figures.
- Delivery: choose canvas proportions from the evidence layout and destination;
  do not force every composite into 16:9. Preserve meaningful temporal detail.
  Check the encoded video at its actual presentation or viewing size for
  readable labels, synchronization and compression artifacts.

## Marking uncertainty
- `[UNVERIFIED: reason]` inline, where a claim has no traceable source.
- `~~old claim~~ [superseded YYYY-MM-DD by <source>]` where a claim is replaced.
- A conclusion drawn beyond the sources opens with "The sources do not address
  this directly, but".

## Proposing changes
Classify every finding as exactly one, and label it:
- `APPLY:` the agent writes it without asking.
- `FLAG:` a human confirms before anything changes.

## Observations
One file per observation, `observations/YYYY-MM-DD_<topic>.md`, named per
[NAMING.md](NAMING.md). Frontmatter carries the usual fields plus:

```yaml
trigger: correction | gap | ambiguity | contradiction
target: <the standards file the trigger touched, or none>
resolved: <commit hash that addressed it, absent while still open>
```

The body is three labeled lines and nothing else:
- **Doing:** the task in progress when the trigger fired.
- **Hit:** the rule that was missing, ambiguous, or contradicted, quoted where
  one exists.
- **Did:** what the agent did instead, including asking.

No proposal, no recommendation, no fix. An observation records one occurrence
so that a later pass can count how often it recurs.

After the resolving commit exists, set the observation's `resolved:` to that
hash. Until then it remains open and is re-raised per BEHAVIOR.md's Amendment
section.

## Meeting notes
Every Volar meeting's notes, on any surface, take this shape, in this order:
- Title: `# YYYY-MM-DD <meeting title>`, the title per [NAMING.md](NAMING.md).
- `**Date:**` the meeting date.
- `**Attendees:**` every participant, as a Slack mention where they have one.
- `**Notes:**` one top-level bullet per topic or thread, findings as
  sub-bullets, open questions prefixed "Open question:".
- `**Actions**:` one checkbox per action, owners in brackets at the end
  (`[ ] <action> [@owner]`), sub-actions as nested checkboxes.

## Slack
- Opens with the sentinel `SLACK_SUMMARY` alone on its line.
- Plain text. No markdown headings.
- One bullet per fact, each led by an emoji, each ending in a value or `None`.
- Where one fact is "what a human might need to act on," that bullet leads,
  and its emoji carries the verdict directly: 🟢 for `None`, 🟡 naming what it
  found. No separate verdict bullet: a message with no such fact needs no
  substitute for one, and a message that has one already has a bullet for it.
- Under 800 characters.
- The block is the last thing emitted. Nothing follows the closing bullet.

## Frontmatter
Every Markdown file an agent writes opens with:

```yaml
date: YYYY-MM-DD
```

A file that leaves the repository, synced to Drive or published, also carries
`agent:`, a canonical slug per [NAMING.md](NAMING.md). History records the
author of a file that stays in git.

The destination repository's `AGENTS.md` adds the fields its pages require.
