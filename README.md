# Witnessed vs. Carried: your architecture doc is lying

**A six-step audit that brings any system's self-description back into
contact with reality — and a two-letter marking discipline that keeps it
there.**

Joshua P. Suich · [ORCID 0009-0000-0827-467X](https://orcid.org/0009-0000-0827-467X) · July 2026

---

## The problem

Every system of any size keeps a compressed self-description: the
architecture doc, the README, the runbook, the dashboard, the diagram on
the wall, the model in the tech lead's head. These are maps, and maps rot.
Not dramatically — one entry at a time, as the territory changes and the
map doesn't. The dangerous part isn't the rot; it's that **the map keeps
being trusted at full confidence long after its entries stopped being
checked**.

The usual responses fail in known ways. "Keep docs updated" is an
aspiration, not a mechanism. Doc-generation from code captures only what
code can express. Review cadences check that the doc *reads* well, not
that it's *true*.

The mechanism that works is embarrassingly small: **stop letting the map
carry claims at a single confidence level.** Every entry gets one of two
marks:

- **[W] Witnessed** — confirmed present in the reliable channel: the
  running system, the repo, the migration that actually applied, the test
  that actually passed. Someone looked, recently enough to matter.
- **[C] Carried** — held in working memory or inherited from an older
  version of the map. Believed, plausible, probably true — but not
  currently confirmed by anything a third party could inspect.

One rule makes the discipline load-bearing:

> **The self-description must never assert as witnessed what the reliable
> channel does not hold.**

A doc full of [C] marks is not a failure — it's an honest doc. The failure
mode this kills is the *unmarked* doc, where every claim reads as
witnessed and none of them says when it was last checked.

## The six-step audit

Run this when inheriting a system, before an architecture decision, after
any substantial change, or on any doc nobody has touched in a quarter.

1. **Identify the self-description.** Name the artifact you're auditing.
   Be honest about which one actually governs behavior — often it's the
   diagram people quote, not the wiki page nobody reads.
2. **Confront it with current reality.** Walk the map against the reliable
   channel — the running system, the repository, the actual configs. Entry
   by entry. No batching, no sampling the easy ones.
3. **Mark every entry [W] or [C].** No third state. "Should be true" is
   [C]. "Was true at launch" is [C]. "I checked this morning" is [W].
4. **Reground.** For entries that matter and are marked [C], do the check
   or explicitly decide not to — recording *that decision* with its
   reason. Unresolved [C] entries stay visibly [C].
5. **Install through the reliable channel.** Corrections go into the
   channel that can actually hold them — the repo, the config management,
   the migration — not into a side-note that becomes the next generation
   of rot.
6. **Verify fidelity.** Re-walk the changed entries. The audit's own claim
   ("this map is now current") must itself be witnessed, not carried.

## Why it works when cadences don't

The marking converts documentation from a *content* problem into an
*evidence* problem. A reviewer no longer asks "is this well written" —
they ask "what's the newest [W] date on anything load-bearing," which is
checkable in seconds and embarrassing in exactly the right way. Staleness
becomes visible *inside* the artifact instead of being a property someone
has to remember.

It also composes with AI-assisted work unusually well. An LLM session
handed a marked doc knows precisely what it may rely on and what it must
re-verify — which is the difference between an assistant that builds on
reality and one that builds on last quarter's beliefs. (The rule
generalizes: an AI system's own claims about a codebase are [C] until a
tool call makes them [W].)

## Checklist form

A copy-pasteable version is in [`CHECKLIST.md`](CHECKLIST.md) — one page,
suitable for dropping into a repo or a runbook review.

## Provenance

This discipline was developed and is in daily use in a single-practitioner
engineering corpus, where the standing rule is that the working index is
regrounded by exactly this procedure after every substantive work cycle —
including, the first time it was run, on the very index that prompted the
discipline. It is
one of a family of published practice disciplines: see
[practice-contracts](https://github.com/jsuich/practice-contracts) for the
catalog and
[engineering-bench-template](https://github.com/jsuich/engineering-bench-template)
for a project scaffold that enforces the adjacent session-state discipline.

Questions or a system whose map you no longer trust:
[LinkedIn](https://www.linkedin.com/in/jsuich) · jsuich@gmail.com

License: CC BY 4.0.
