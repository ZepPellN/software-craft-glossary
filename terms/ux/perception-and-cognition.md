# UX — Perception and cognition

Concepts for how users experience speed, effort, meaning, and control.

### Perceived latency

**Meaning.** How long a wait feels to the user, which may differ from measured latency. Visible progress often feels faster than an identical blank wait.

**Use.** Loading screens, mutations, startup, navigation, media playback, and any place users complain that something “feels slow.”

**Ask.** What does the user see during the wait, and does it communicate progress, continuity, or arrival?

**Moves.** Render useful content early, use progressive disclosure of loaded sections, show determinate progress when duration is known, preserve context, and avoid blocking input unnecessarily.

**Verify.** Compare measured timings with user perception; inspect filmstrips, loading states, and time-to-first-useful-content rather than only total completion time.

**Adjacent.** Actual latency, skeleton screen, optimistic UI, loading priority.

### Cognitive load

**Meaning.** The amount of working memory and attention a task demands. Interfaces fail when they make users hold or calculate information the system could carry for them.

**Use.** Dense forms, complex settings, onboarding, dashboards, error states, and multi-step flows.

**Ask.** What must the user remember, compare, decode, or calculate that the interface could make visible or unnecessary?

**Moves.** Group related decisions, reduce simultaneous choices, externalize state, use defaults, chunk steps, remove duplicate concepts, and postpone rare options.

**Verify.** Watch users complete the task without instructions; measure hesitation, backtracking, errors, and abandonment.

**Adjacent.** Progressive disclosure, recognition over recall, information scent, choice overload.

### Recognition over recall

**Meaning.** People are usually better at recognizing the right option than remembering it unaided. Interfaces should make possibilities visible rather than demand memory.

**Use.** Commands, navigation, forms, filters, file pickers, and recovery flows.

**Ask.** Is the user required to remember a command, location, exact spelling, or prior state when a visible cue could replace that memory?

**Moves.** Use visible labels, examples, autocomplete, recent items, previews, sensible defaults, and clear persistent navigation.

**Verify.** Test first-time and returning users without training; count help lookups and memory-dependent failures.

**Adjacent.** Cognitive load, affordance, information scent, mental model.

### Hick's law

**Meaning.** Decision time grows as the number and complexity of choices grows. More visible options usually cost more attention.

**Use.** Menus, pricing pages, settings, onboarding, toolbars, and empty states.

**Ask.** Which choices are genuinely needed now, and which are merely available?

**Moves.** Reduce the initial set, rank by likelihood, group related choices, use progressive disclosure, and make one recommended path clear.

**Verify.** Compare time-to-choice and abandonment before and after reducing or sequencing choices.

**Adjacent.** Progressive disclosure, choice overload, cognitive load, Fitts's law.

### Fitts's law

**Meaning.** The time to acquire a target depends on its size and distance. Small or distant controls are harder to hit, especially on touch and pointer devices.

**Use.** Buttons, icons, menus, hit areas, floating controls, destructive actions, and mobile interfaces.

**Ask.** Are frequent actions large and close enough, while rare or dangerous actions are not accidentally easy to hit?

**Moves.** Increase hit area beyond visual bounds, place frequent actions near the user's current context, separate destructive targets, and respect platform minimum target sizes.

**Verify.** Test with touch, pointer, zoom, tremor, and one-handed use; inspect hit areas rather than only visual glyphs.

**Adjacent.** Hit target size, Hick's law, destructive action protection, hysteresis.

### Jakob's law

**Meaning.** Users spend most of their time in other products, so they bring expectations formed elsewhere. Familiar patterns reduce learning cost unless there is a strong reason to deviate.

**Use.** Navigation, icons, gestures, form conventions, placement of account/settings/search, and platform-specific behavior.

**Ask.** Are we inventing a new pattern because it is better, or merely because it is different?

**Moves.** Follow platform and category conventions for common tasks; reserve novelty for the product's actual differentiator; label unfamiliar interactions.

**Verify.** Test whether first-time users predict behavior correctly before being taught.

**Adjacent.** Mental model, affordance, recognition over recall, platform convention.

### Mental model

**Meaning.** The user's internal explanation of what the system is, how it works, and what an action will do. Users act on that model, not on the implementation model.

**Use.** Onboarding, navigation, permissions, sync, billing, destructive actions, automation, and any system with hidden state.

**Ask.** What does the user believe is happening, and where does that belief diverge from system reality?

**Moves.** Name objects in the user's language, expose causal feedback, make state visible, align metaphors with behavior, and correct misleading expectations early.

**Verify.** Ask users to predict outcomes before acting; compare predictions across common and edge cases.

**Adjacent.** Information scent, affordance, feedback, visibility of system status.

### Affordance

**Meaning.** The perceived possibility of action offered by an object. A control that looks clickable invites clicking; a control that looks static does not.

**Use.** Buttons, cards, rows, links, draggable objects, toggles, sliders, and touch interfaces.

**Ask.** Can users tell what actions are available before they experiment?

**Moves.** Use platform-native control shapes, consistent visual treatment, cursor/hover/focus feedback, labels, shadows, handles, and spatial placement that matches the action.

**Verify.** Ask users what they think can be clicked, dragged, edited, or expanded before letting them interact.

**Adjacent.** Signifier, feedback, direct manipulation, exit affordance.

### Signifier

**Meaning.** The explicit cue that communicates where an action is possible. Signifiers make affordances discoverable; an affordance may exist, but users need a perceptible sign to discover it.

**Use.** Icon-only controls, hidden gestures, truncation, expandable sections, drag-and-drop, and nested menus.

**Ask.** What visible cue tells the user that this hidden action exists?

**Moves.** Add labels, chevrons, handles, overflow icons, hint motion, keyboard shortcuts in menus, and persistent cues for hidden content.

**Verify.** Test discoverability without hints; hidden actions with no signifier should count as missing for most users.

**Adjacent.** Affordance, progressive disclosure, hidden-content cue, wayfinding.

### Visibility of system status

**Meaning.** Users should be able to tell what the system is doing and what state it is in within a reasonable time.

**Use.** Saving, syncing, uploading, loading, background jobs, connectivity, automation, and permission states.

**Ask.** After every meaningful action, can the user tell whether it is pending, succeeded, failed, or still unchanged?

**Moves.** Provide timely feedback, persistent state labels where ambiguity is costly, progress for long operations, and honest recovery paths.

**Verify.** Trace every state transition and confirm there is a visible, accurate representation for pending, success, failure, cancellation, and retry.

**Adjacent.** Feedback, perceived latency, optimistic UI, error recovery.

### Response time limits

**Meaning.** User perception changes at distinct latency thresholds: an action can feel instant, continuous, delayed, or broken depending on how long feedback takes.

**Use.** Performance budgets, input feedback, navigation, mutations, startup, and any interaction where small timing differences change user behavior.

**Ask.** Which operations cross perceptual thresholds, and what feedback is visible before and after each threshold?

**Moves.** Set explicit targets for input acknowledgment, first useful content, and completed work; render immediate acknowledgment, then progressive results; prioritize interaction latency over cosmetic throughput.

**Verify.** Measure event-to-feedback and event-to-completion at p50, p95, and p99 on real devices and networks; compare the timings with the intended thresholds.

**Adjacent.** Perceived latency, Doherty threshold, tail latency, visibility of system status.


### Doherty threshold

**Meaning.** A classic rule of thumb that user engagement rises when a system responds in roughly 400 milliseconds or less. It is a useful target for tight task loops, not a universal law.

**Use.** Short repeated interactions such as editing, querying, navigating, command execution, and collaborative work.

**Ask.** Does the system stay inside the fast conversational loop for the operations users repeat most often?

**Moves.** Optimize the common path first, remove blocking round-trips, cache or prefetch likely data, and give immediate local feedback when completion cannot be instant.

**Verify.** Measure the repeated task loop end to end; check whether the median and tail remain near the chosen sub-second target.

**Adjacent.** Response time limits, perceived latency, prefetch on intent, optimistic UI.

### Gulf of execution and gulf of evaluation

**Meaning.** The gulf of execution is the gap between what a user intends to do and the actions the interface makes available; the gulf of evaluation is the gap between what the system actually did and how easily the user can perceive and interpret that new state.

**Use.** Diagnosing confusing workflows, complex forms, async background jobs, CLI tools, and agentic systems where users hesitate before acting or cannot tell whether an action worked.

**Ask.** Is the user stuck figuring out *how* to express their goal (execution), or stuck figuring out *what just happened* after they acted (evaluation)?

**Moves.** Bridge execution with clear affordances, verb-first actions, and natural mappings; bridge evaluation with immediate visible state changes, concrete feedback, and unambiguous success/error indicators.

**Verify.** Watch first-time users attempt a core task without hints and log whether hesitation happens before the click (execution) or after the click (evaluation).

**Adjacent.** Affordance, signifier, visibility of system status, mental model.

### Mode error

**Meaning.** Performing an action that would be right in one system mode while the interface is silently in a different mode, producing an unexpected or destructive result.

**Use.** Modal editors, Caps Lock / Vim-like shortcuts, edit-vs-view states, drawing tools, staging-vs-production consoles, and AI dry-run vs live-execute modes.

**Ask.** Can the user accidentally trigger the wrong behavior because the active mode looks nearly identical to the default mode?

**Moves.** Eliminate unnecessary modes first; where modes are essential, make them unmistakable (persistent visual/environmental cues), prefer quasi-modes (hold-to-engage) for brief states, and auto-return to safe defaults after completion.

**Verify.** Interrupt a user mid-task for 10 seconds and ask them which mode is active from the screen alone; if they have to guess, the mode indicator is too weak.

**Adjacent.** Poka-yoke, visibility of system status, destructive action protection, adjustable autonomy.

### Natural mapping

**Meaning.** Aligning the spatial layout, direction, or grouping of controls directly with the physical or conceptual arrangement of the things they affect so the relationship needs no memorized labels.

**Use.** Multi-pane splitters, media controls, spatial sliders, directional navigation, hardware/IoT dashboards, and layout editors.

**Ask.** Does the user have to read legends or test buttons by trial and error to discover which control maps to which target?

**Moves.** Place controls physically adjacent to the object they modify, match directional controls to movement axes, and align slider/toggle directions with cultural conventions (left-to-right or bottom-to-top for increase).

**Verify.** Remove helper text temporarily and ask someone unfamiliar with the screen to predict what each control affects before clicking it.

**Adjacent.** Direct manipulation, affordance, mental model, gulf of execution and gulf of evaluation.

### Cognitive viscosity and premature commitment

**Meaning.** Viscosity is high resistance to changing an earlier decision once work is underway; premature commitment forces users to make consequential choices before they have enough information to make them well.

**Use.** Multi-step wizards, project setup flows, schema/config builders, taxonomy design, and agent planning prompts.

**Ask.** Does the interface force users to pick rigid names, categories, or architectures upfront—and punish them with tedious rework if they want to change their mind later?

**Moves.** Provide sensible defaults so users can start immediately, defer non-essential choices until relevant, make renaming/re-scoping cheap and atomic, and let users revise earlier steps without losing downstream work.

**Verify.** Run a "change your mind halfway" test: alter an early choice mid-flow and count how many manual steps are required to recover.

**Adjacent.** Sensible defaults, undo over confirm, progressive disclosure, pit of success.

### Cognitive offloading

**Meaning.** Externalizing memory, calculation, or tracking work onto the interface—through checklists, previews, saved state, inline diffs, and visible history—so the user's working memory stays free for judgment.

**Use.** Multi-step workflows, code review tools, comparison views, financial/booking flows, and long reading or research surfaces.

**Ask.** Is the user forced to remember numbers, IDs, or earlier selections across screens, or keep scratch notes outside the app?

**Moves.** Keep relevant context visible beside the decision point, show live diffs/summaries before submission, persist drafts and progress automatically, and display concrete computed outcomes rather than raw inputs.

**Verify.** Observe whether users copy values to a scratchpad, open duplicate tabs to compare, or flip back and forth between screens to recall prior inputs.

**Adjacent.** Recognition over recall, cognitive load, Miller's law and Tesler's law, autosave.

### Change blindness and inattentional blindness

**Meaning.** Change blindness is failing to notice a visual change that occurs during a blink, transition, or out-of-focus moment; inattentional blindness is missing an obvious element right on screen because attention is locked on another task.

**Use.** Live-updating dashboards, toast notifications, inline status updates, form validation errors, and background agent edits.

**Ask.** If a status or value changes quietly outside the user's current focal point, will they actually notice it?

**Moves.** Place feedback directly adjacent to the user's active focus (not a distant corner), use brief subtle motion or highlight pulses for state changes that matter, and avoid silent background mutations during navigation.

**Verify.** Trigger an asynchronous update or validation error while a test user is focused on another region of the page and check whether they spot it within 2 seconds.

**Adjacent.** Visibility of system status, impact frame, object constancy, Von Restorff effect (isolation effect).

### Von Restorff effect (isolation effect)

**Meaning.** When multiple similar items are presented together, the single item that visually differs from the rest is far more likely to be noticed and remembered.

**Use.** Primary call-to-action buttons, recommended pricing tiers, critical alerts, active navigation states, and highlighting the one anomaly in a table.

**Ask.** Are too many buttons and badges shouting for attention at once so nothing actually stands out?

**Moves.** Reserve high-contrast accent fills and distinct styling strictly for the one primary action or key exception per view; keep competing elements visually quiet and uniform.

**Verify.** Apply a squint test to the screen: only one primary focal point or deliberate exception should pop out immediately.

**Adjacent.** Visual hierarchy, squint test, salience, semantic colour tokens and neutral ramps.

### Aesthetic-usability effect

**Meaning.** Users perceive visually refined, coherent interfaces as easier to use and are more forgiving of minor friction—though polish can also mask real usability flaws during casual review.

**Use.** Product design reviews, early prototypes, user testing, and balancing craft polish against structural UX fixes.

**Ask.** Is visual polish earning genuine trust and calm comprehension, or hiding broken workflows that fail under real task pressure?

**Moves.** Invest in visual coherence (typography, alignment, spacing, contrast) to lower initial anxiety, while always pairing aesthetic reviews with task-completion usability tests so looks never substitute for working flows.

**Verify.** Measure actual task success rates, error counts, and time-on-task alongside subjective impressions; never rely on "looks great" alone as proof of usability.

**Adjacent.** Visual hierarchy, heuristic evaluation, squint test, paper cuts.

### Miller's law and Tesler's law

**Meaning.** Miller's law observes that human working memory holds only a small number of chunks at once (roughly 4–7), favoring clear chunking over flat walls of items; Tesler's law (conservation of complexity) states that every system has irreducible complexity that cannot be destroyed—only shifted between the user and the system.

**Use.** Navigation menus, pricing/comparison tables, dense forms, settings panels, and deciding how much intelligence or automation the system should absorb.

**Ask.** Are we overwhelming working memory with unchunked lists (Miller), or pretending to "simplify" the UI while pushing hidden configuration burden onto the user (Tesler)?

**Moves.** Group dense choices into meaningful semantic chunks of 3–5 items, and absorb mechanical complexity into smart defaults, parsers, and automation instead of hiding required controls behind cryptic shortcuts.

**Verify.** Inspect dense screens for ungrouped lists longer than 7 items, and check whether "minimalist" screens actually push extra manual work onto users.

**Adjacent.** Cognitive load, Hick's law, progressive disclosure, cognitive offloading.

### Goal gradient and Zeigarnik effects

**Meaning.** The goal gradient effect observes that motivation accelerates as people get visibly closer to finishing a goal; the Zeigarnik effect observes that people remember and feel pulled to complete unfinished tasks more than completed ones.

**Use.** Onboarding checklists, multi-step forms, reading/learning catch-up trackers, batch review queues, and setup wizards.

**Ask.** Can the user see how close they are to done and resume unfinished progress effortlessly, or does a long list feel endless and demoralizing?

**Moves.** Show concrete, honest progress indicators (such as `12 / 40` completed or remaining steps), break large chores into finite completable chapters, and save partial progress so returning feels like continuing rather than starting over.

**Verify.** Compare completion rates and drop-off points with and without clear progress framing; ensure progress indicators never use fake pre-filled bars that erode trust.

**Adjacent.** Visibility of system status, peak-end rule, core loop, state persistence.
