# UX — Navigation and information architecture

Concepts for whether people can find, understand, and move toward what they need.

### Information scent

**Meaning.** How strongly a label, link, or snippet signals that it leads toward the user's goal.

**Use.** Navigation labels, cards, search results, documentation, settings, empty states, and calls to action.

**Ask.** From the user's goal, does this label smell like the destination or like organizational jargon?

**Moves.** Use the user's words, name outcomes and objects, prefer specific labels over vague categories, and make snippets answer “what will I get?”

**Verify.** Test label-only navigation prediction before users click. Measure wrong turns, backtracking, search refinement, and abandonment.

**Adjacent.** Mental model, recognition over recall, search snippet, wayfinding.

### Progressive disclosure

**Meaning.** Complexity is revealed in stages: the common path first, advanced detail only when requested or needed.

**Use.** Forms, settings, filters, dashboards, onboarding, expert tools, documentation, and feature-rich interfaces.

**Ask.** Which options are needed by most users now, and which only by a minority or later step?

**Moves.** Put essentials in the default path, provide a visible disclosure cue, preserve advanced state, and never hide required actions without signaling them.

**Verify.** Test both novice completion and expert reachability. Hidden content without a cue is effectively absent.

**Adjacent.** Cognitive load, Hick's law, signifier, hidden-content cue.

### Wayfinding

**Meaning.** The interface's ability to help users know where they are, where they can go, and how to return.

**Use.** Multi-page apps, documentation, onboarding, checkout, dashboards, and deep hierarchies.

**Ask.** Can users orient themselves after landing deep inside the product without starting from the home page?

**Moves.** Use stable navigation, descriptive headings, breadcrumbs where hierarchy matters, current-state indicators, deep links, and consistent spatial structure.

**Verify.** Start users at deep links and ask them to describe location, parent scope, and available next steps.

**Adjacent.** Orientation cue, breadcrumbs, spatial consistency, information scent.

### Breadcrumbs

**Meaning.** A compact trail of hierarchical context that shows where the current page sits and allows upward navigation.

**Use.** Deep documentation, catalogs, settings, admin tools, file-like hierarchies, and multi-level resources.

**Ask.** Is hierarchy real and useful enough that users need to move upward, or would breadcrumbs merely duplicate navigation?

**Moves.** Show meaningful ancestors, truncate carefully, keep the current page non-clickable, and preserve labels users recognize.

**Verify.** Test at narrow widths, deep nesting, localization, and keyboard/screen-reader use.

**Adjacent.** Wayfinding, content hierarchy, deep linking, orientation cue.

### Content hierarchy

**Meaning.** The ordering and emphasis of information according to importance, sequence, and relationships rather than visual noise.

**Use.** Landing pages, dashboards, settings, forms, articles, error states, and data-dense screens.

**Ask.** Does the first thing users see answer the first question they actually have?

**Moves.** Put primary outcomes before secondary detail, group related information, use headings that name content, and make the next action visually unambiguous.

**Verify.** Scan tests, squint tests, and user recall should confirm the intended order; validate at mobile and zoomed widths.

**Adjacent.** Progressive disclosure, wayfinding, typography hierarchy, cognitive load.

### Deep linking

**Meaning.** A URL or route can represent a specific object, state, or location so users can share, return, or recover context.

**Use.** Detail pages, filtered views, tabs, onboarding states, search results, collaboration, and support.

**Ask.** If the user copies the current link, does another person — or the same user later — land in the same meaningful place?

**Moves.** Encode durable object identity and meaningful state in routes, avoid ephemeral client-only state for shareable views, and handle missing permissions gracefully.

**Verify.** Test refresh, back/forward, sharing, logged-out access, deleted objects, and permission differences.

**Adjacent.** Wayfinding, state restoration, orientation cue, graceful degradation.

### Keyboard-first interface

**Meaning.** An interface designed so primary work can be done efficiently from the keyboard rather than treating keyboard access as a secondary accessibility patch.

**Use.** Power-user tools, command-driven workflows, dense tables, editors, admin systems, and any product where speed matters.

**Ask.** Can a user discover, navigate, act, and recover without reaching for a pointer or memorizing hidden conventions?

**Moves.** Provide visible focus, predictable tab order, shortcuts for repeated actions, command search, contextual shortcut help, and non-modal escape paths.

**Verify.** Complete core tasks keyboard-only and measure time, errors, and discovery; include users who rely on keyboards as well as power users.

**Adjacent.** Keyboard operability, command palette, recognition over recall, low floor high ceiling.


### Command palette

**Meaning.** A searchable command surface that lets users invoke actions, navigate, and inspect context without hunting through menus. It compresses a large capability set behind a lightweight entry point.

**Use.** Complex applications, editors, dashboards, admin tools, and products with many infrequently used actions.

**Ask.** Can users find the action they mean even when they do not know where it lives or exactly what it is called?

**Moves.** Index commands, entities, and navigation targets; rank by context and recency; support aliases, keyboard navigation, previews, and clear destructive-action labeling.

**Verify.** Measure command discovery and time-to-action for new and experienced users; test misspellings, synonyms, empty results, and dangerous commands.

**Adjacent.** Keyboard-first interface, recognition over recall, progressive disclosure, escape hatch.

### Faceted navigation

**Meaning.** Filtering and narrowing a collection simultaneously along multiple independent attributes (facets such as source, date, category, status, or price) with live result counts.

**Use.** Search results, catalogs, issue trackers, log viewers, knowledge bases, and large reading digests.

**Ask.** Can users combine orthogonal filters and see how many items remain before clicking into dead-end zero-result views?

**Moves.** Expose high-signal orthogonal facets with live counts, keep active filters visible and individually removable, and provide a one-click reset when filters yield zero matches.

**Verify.** Test combining 3+ facets and clearing them in any order; verify URL/state sync and ensure empty states offer clear recovery actions.

**Adjacent.** Information scent, information foraging, progressive disclosure, wayfinding.

### Information foraging

**Meaning.** The theory that users navigate information environments like foragers—continuously weighing expected information value against the interaction cost of following a link, scanning a list, or switching patches.

**Use.** Knowledge hubs, search results, feeds, newsletters, documentation portals, and dashboard overviews.

**Ask.** Does the interface give enough preview value on each card or section for users to decide rapidly whether to dive deeper or move to the next patch?

**Moves.** Enrich overview surfaces with high-signal summaries, counts, and clear category boundaries so users can judge patch value before clicking; minimize dead-end clicks and pogo-sticking between list and detail pages.

**Verify.** Measure pogo-sticking (opening a link and bouncing back immediately) and time-to-first-useful-find in realistic browsing tasks.

**Adjacent.** Information scent, progressive disclosure, faceted navigation, master-detail.

### Semantic distance

**Meaning.** How closely the terms, categories, and structure of an interface match the mental vocabulary and domain concepts the user already holds.

**Use.** Navigation labels, settings taxonomies, API/CLI naming, error messages, and onboarding copy.

**Ask.** Does the user have to translate internal engineering jargon or org-chart names into their own task before they know where to click?

**Moves.** Name routes, tabs, and actions in the user's task language rather than database tables or internal team names; test category labels with quick card-sorting or five-second recognition checks.

**Verify.** Ask representative users where they expect to find 5 real tasks; high first-click accuracy indicates low semantic distance.

**Adjacent.** Mental model, information scent, gulf of execution and gulf of evaluation, microcopy.

### Scroll restoration and state persistence

**Meaning.** Remembering a user's scroll position, open filters, draft inputs, and active tab across back-navigation, refreshes, and sessions so context is never silently wiped.

**Use.** Feeds, search results, long-form readers, multi-tab workspaces, forms, and local-first tools.

**Ask.** If the user clicks an item and presses Back—or accidentally refreshes the page—are they kicked back to the top with their filters and reading progress lost?

**Moves.** Sync filter/view state to URL query parameters where shareable, persist reading progress and drafts to local storage, and restore exact scroll offsets on history back/forward navigation.

**Verify.** Scroll deep into a filtered list, open a detail view, hit Back, and reload the page; position, filters, and unsaved progress should return intact.

**Adjacent.** Deep linking, autosave, no lost work, scroll anchoring.

### Master-detail

**Meaning.** A split layout pairing a persistent list or outline (master) alongside the full view of the currently selected item (detail) so users can scan and inspect items rapidly without full-page context switches.

**Use.** Email clients, issue trackers, documentation browsers, IDE file trees, settings consoles, and triage queues.

**Ask.** Are users forced to bounce endlessly back and forth between an index page and detail pages when side-by-side browsing would cut navigation friction in half?

**Moves.** Use master-detail on wide viewports with synchronized active selection and keyboard `j`/`k` traversal, and collapse gracefully into stacked navigation or a drawer on narrow mobile widths.

**Verify.** Test rapid triage across 10 consecutive items on desktop and narrow viewports; check that selection state, scroll positions, and back behavior stay independent and predictable.

**Adjacent.** Information foraging, wayfinding, container queries, keyboard-first interface.
