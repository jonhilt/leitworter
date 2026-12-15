# Black-box

**What it is:**

Black-box testing: testing a system only through its public surface, what users or callers can reach, without relying on how it is implemented inside.

**When / why:**

The agent is writing tests while you change code, and its tests reach into internals or mirror the implementation, so they break on refactors. Put the line in your `AGENTS.md` (or another standards file) so the agent tests end-to-end through the public surface as far as practical.

**Exact example (a standards line):**

> Test everything E2E black-box as far as practical.

**Why this packs more than a tip:**

Models already know "black-box" testing means exercising only the public surface, so tests written that way survive refactors and can't just mirror the implementation. It is the positive counterpart to Tautological tests.

**Source:**

- Origin: quoted
- Person / handle: Nate Berkopec (@nateberkopec)
- Date: 14 Dec 2026, 03:52 UK
- URL: https://x.com/nateberkopec/status/2132322846768759070

The post shows a screenshot of the "Testing philosophy" section of his `AGENTS` file, captioned "this has become my standard approach re testing". It is a standards line, not a prompt written for a post. Only the black-box line is locked here. "Never write unit tests" is Nate's own strong stance and is not part of this entry.

**Optional gloss (source's words):**

Full text of the screenshot:

> Test everything E2E black-box (`test/e2e/`) as far as practical. Use integration tests (`apps/*/test/integration/`, `*/tests/`, black-box `package *_test` in Go) for everything else inside a sub-package. Never write unit tests. Enforced by `mise run lint:test-layout`.

**Related:**

- [Tautological tests](tautological-tests.md)
