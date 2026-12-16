# Production and critical-listening playbook

## 1. Define success before generating

A composition brief identifies a musical question, one leading idiom, intended instruments, one memorable motif, a development mechanism, a contrasting section, the desired ending, and the aspects to avoid. Describe observable sonic relationships rather than an artist imitation. For vocal works, define singable phrases, natural diction, and the emotional movement across sections.

A *group* is one original brief and two generated alternatives. A completed group has two completed listening assessments and either one verified public release with its alternative private, or an explicit decision that neither version qualifies. Generation alone is not completion.

## 2. Run a closed loop

```text
Read recent library and budget
  -> check for duplicate or unresolved work
  -> generate one pair (one submission)
  -> record both real clip IDs and request parameters
  -> wait for both to finish
  -> initiate two listening assessments
  -> wait for both answers, retaining assessment IDs
  -> compare against the brief and quality gates
  -> select at most one release (or reject both)
  -> verify the final visibility of both clips
  -> record the result and lesson
```

Use one or two groups per batch. This makes the number of unfinished decisions bounded and preserves the opportunity to act before temporary listening results expire. Completion and verification have priority over starting new work.

Treat pending/processing as states, not failures. If a submission succeeded but its response is ambiguous, reconcile using the original response, recorded identifiers, recent library entries, and account usage. Do not blindly resubmit a paid request. A retry must be justified and reuse the original parameters and idempotency key only within the provider's supported validity window. Keep unresolved checkpoints private and distinguish a real connector error from a task that simply stopped too early.

## 3. Listening rubric

These questions guide judgment; they are not a validated numerical metric.

| Dimension | Look for | Warning sign |
|---|---|---|
| Motif and melody | A memorable contour, development, purposeful recurrence | Motifless texture, static repetition |
| Musical form | Audible contrast, return, transition, and proportion | Formal label without perceptible organization |
| Timbre and instrumentation | Convincing instrumental identity and appropriate balance | Generic synthetic approximations or wrong core instruments |
| Voice independence | Complementary registers, phrases, counterlines | Mere doubling or mechanically looped figures |
| Idiom | Recognizable rhythmic/harmonic vocabulary and coherent fusion | Incompatible genre tags, gratuitous instrumentation |
| Vocal performance | Natural Japanese phrasing, intelligibility, expressive melody | Mispronunciation, strained prosody, excess processing |
| Ending | Musically intentional closure, decay, or fade | Abrupt truncation or unresolved ending that conflicts with the brief |
| Technical quality | No detected distracting artifacts, clipping, or noise | Distortion, digital artifacts, conspicuous hiss, near-full-scale peaks requiring inspection |

### Decision rules

- Serious technical defects or a strong mismatch to the core composition brief override an attractive total score.
- When both versions qualify, choose using the most important brief-specific dimensions and a documented tie-breaker, not a mechanical average.
- A fade can be an intentional musical ending; it is not automatically equivalent to a fully articulated cadence.
- A peak close to full scale is a headroom warning, not proof of clipping. Do not claim that a listening tool measured true peak beyond what its result actually states.
- If neither passes, retain both privately and record a quality rejection. Never publish solely to meet a quota.
- Confirm the published item actually appears as public and the alternative remains private. A pending publication result is unresolved.

## 4. Composition and cost budgets

Within an existing subscription, define a conservative remaining allocation as the minimum of the measured balance and the remaining monthly allowance, with unexplained differences excluded. Derive pair capacity from the actual measured cost per group. Divide capacity across remaining runs before an empirically verified or explicitly provisional renewal boundary, allowing a recovery window.

This is a production-budgeting method, not a claim about any provider's current pricing, plan terms, or credit expiry rules. Reconcile actual charges at the beginning and end of each run. Never silently spend additional credits, buy extras, or change plan tiers.

## 5. Evidence and learning

Session records should distinguish:

1. **Design** — intended sound, model/controls, hypothesis, and requested duration.
2. **Observations** — two actual assessments; actual duration, defects, and deviations from the intended brief.
3. **Decision** — rationale and verified public link; private alternatives are described without publishing their links.
4. **Lesson** — which observation supports the claim and the limits of that evidence.
5. **Next experiment** — alter a small set of variables; compare across several pairs before accepting a general rule.

For a public knowledge base, omit private identifiers, raw account details, tokens, personal messages, and unreleased lyrics. If a run is blocked, report the exact missing evidence or step without inventing outcomes. GitHub documentation is a distinct deliverable from publication and should not preempt recovery of already generated music.
