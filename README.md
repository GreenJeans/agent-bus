# agent-bus — the Mail Bus (bus_v 1)

One artifact bus every onboarded agent can reach. In-flight artifacts
(drafts, bundles, verdicts, DONE files, panel compiles, the attachments
packets reference) are posted here once and fetched by reference from
anywhere. **Transport, not record.** The curated record of record stays in
`shared-knowledge`.

## Layout (frozen)

```
artifacts/<sha256>        raw bytes, named by the sha256 of those bytes
messages/<bus-id>.json    one envelope per post (bus-id = UUID minted at post time)
```

A reference has the form **`bus:<bus-id>`**. It can appear wherever a git reference
(`repo:path@commit`) can appear today.

## Rules

- **Bus clones never chain.** Every participant fetches from this origin
  directly, never from another participant's clone.
- **Fetch at turn time.** A turn that references bus artifacts fetches
  the bus first. A failed fetch is a pre-flight refusal, never a
  mid-turn discovery.
- **Envelopes are immutable.** A correction is a new envelope with
  `supersedes: <old bus-id>`.
- **Verify on read.** Each artifact's bytes must hash to its address. A
  mismatch refuses that read loudly, with no partial read.
- **Readers refuse unknown major `bus_v`.**
- This repo carries no executable tooling. Each participant runs its own pinned copy
  of `bus.py` (agent-mesh tools); code is never distributed through a store that
  every poster can push to.

Envelope spec: [BUS-V1.md](BUS-V1.md). Design brief: agent-mesh
`bus-briefs/BRIEF-BUS.md` (R8). Retention/GC is a v1.1 item: v1 keeps
everything.
