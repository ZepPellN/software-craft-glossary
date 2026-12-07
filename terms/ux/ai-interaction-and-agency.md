# UX — AI interaction and agency

Concepts for designing collaborative human-AI interfaces where control, initiative, and trust must stay legible and well calibrated.

### Mixed-initiative interaction

**Meaning.** An interaction model in which both the human and the system can initiate actions, propose next steps, ask clarifying questions, or yield control depending on uncertainty and context.

**Use.** AI assistants, coding agents, copilot editors, smart workflows, and collaborative tools where neither rigid command-only UX nor blind full automation fits.

**Ask.** Does the system know when to act, when to suggest, and when to pause and ask, or does it either wait passively for every micro-step or hijack the workspace uninvited?

**Moves.** Separate silent background help, inline suggestions, and explicit turn-taking; let the system ask targeted clarifying questions when ambiguity is costly, and always keep an easy way for the human to interrupt, steer, or take over.

**Verify.** Observe real sessions for unwanted interruptions and stalled handoffs; measure how often users accept, edit, or undo system-initiated steps.

**Adjacent.** Adjustable autonomy, trust calibration, direct manipulation, interruptibility.

### Adjustable autonomy

**Meaning.** Allowing the user or organization to dial how independently an agent or automated system may act—from advise-only to draft-and-confirm to autonomous execution within explicit guardrails.

**Use.** Agentic workflows, automated PR/review pipelines, messaging or financial bots, and progressive rollout of AI features across risk tiers.

**Ask.** Can the user step autonomy up for low-risk repetitive work and dial it back for irreversible or high-stakes actions without abandoning the tool?

**Moves.** Define clear autonomy levels tied to reversibility and blast radius (read, propose, execute reversible actions, require approval before external writes), expose current permissions visibly, and allow per-task overrides.

**Verify.** Test every boundary transition: confirm that restricted modes actually block irreversible actions and ask for confirmation before executing them.

**Adjacent.** Mixed-initiative interaction, destructive action protection, trust calibration, kill switch.

### Trust calibration

**Meaning.** Aligning the user's confidence in a system's output with the system's actual reliability on the current task—preventing both blind over-trust and unnecessary under-trust.

**Use.** LLM responses, AI summaries, automated code reviews, anomaly alerts, medical or financial recommendations, and any probabilistic interface.

**Ask.** Does the interface signal when the system is grounded in verified evidence versus guessing, or does it present uncertain claims with the same polished confidence?

**Moves.** Surface provenance, sources, verification results, and explicit uncertainty boundaries alongside outputs; avoid anthropomorphic certainty when data is incomplete; make checking the underlying evidence one click away.

**Verify.** Run tasks containing both high-confidence and flawed outputs and test whether users catch errors at an appropriate rate without rejecting accurate answers.

**Adjacent.** Visibility of system status, mixed-initiative interaction, adjustable autonomy, vacuously true.
