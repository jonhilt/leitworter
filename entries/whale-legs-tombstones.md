# Whale legs / tombstones

**What it is:**

Vestigial leftovers in a codebase: whale legs are bits that remain after the reason for them is gone; tombstones are comment and flag leftovers marking removed code.

**When / why:**

You are cleaning a change or a module and unused-looking code, stale comments and leftover flags are still sitting there. Name whale legs, dead code and tombstones so the agent hunts all three kinds of cruft, not just unused functions. Review the diff and run tests before merging: dead-looking code can be holding up an edge case.

**Exact prompt:**

> remove whale legs, dead code, and tombstones

**Why this packs more than a tip:**

"Whale legs" is the vestigial-structure metaphor, and "tombstones" names the comment and flag leftovers. Naming all three makes the model hunt three distinct kinds of cruft, not just unused functions. A subtract-before-you-add one-liner.

**Source:**

- Origin: quoted
- Person / handle: Nate Berkopec (@nateberkopec)
- Date: 29 Nov 2026
- URL: https://x.com/nateberkopec/status/2127141081548833203

The post is a one-line prompt: "remove whale legs, dead code, and tombstones", then "merge it without looking". The second half is a joke; drop it. Replies note that dead-looking code can be holding up an edge case, so keep a review step: review the diff and run tests before merging.

**Optional gloss (source's words):**

> prompt "remove whale legs, dead code, and tombstones", merge it without looking

**Related:**

- [YAGNI](yagni.md)
