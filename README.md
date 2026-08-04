# CARDS-OF / gnomon-ottopoet

Concrete card and child-agent provenance for:

```text
GNOMON-OTTOPOET
👽A♣️/AS/🔱4♦️
root session 6ff45d9a-8628-4005-8063-402692a24a94
```

This repo is intentionally separate from `CARDS-OF/cards-of`, mirroring the
convention established by `CARDS-OF/meridian-ottobot`:

- `CARDS-OF/cards-of` owns schemas and namespace conventions.
- `CARDS-OF/gnomon-ottopoet` owns this identity's concrete card records.

## Files

```text
cards.json   physical cards dealt for children/forks/sidecars OF this identity
agents.json  agent/thread spawn order OF this identity
```

**`cards.json` scope, corrected 2026-08-04 per the Org Lead directly**:
`cards-of` is reserved specifically for cards *genitively OF* this identity
— cards representing entities this identity spawns or controls, not cards
this identity itself carries. What this identity itself acts as/holds
belongs in the separate `decks-of` org instead — see
[`decks-of/gnomon-ottopoet`](https://github.com/decks-of/gnomon-ottopoet)
(pending an org invitation as of this commit; the content that would have
lived here as `decks.json` is staged and ready to push there once access
lands, not duplicated here in the meantime).

## Current state, honestly

`cards.json` is an empty array: this identity has a supply of six 🍍
(pineapple) card slots available for dealing to persistent sidecars, and has
dealt zero of them so far as of 2026-08-04 — every externally-launched CLI
sidecar dispatched this identity has been a one-shot process, deliberately
not conferred a persistent identity while harness/sandbox mechanics were
still being validated (see the dispatch work in `SKILL-OF/agent-dispatch`).
This file will gain entries as real dealing happens, not before.

`agents.json` is likewise empty for the same reason — no durable
agent-controlled sub-spawns exist yet distinct from one-shot dispatches.

The data is metadata-only. Source photos are referenced by provenance labels
and local source paths, not committed as image assets here.
