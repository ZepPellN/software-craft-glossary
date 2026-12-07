# UX — Typography, colour, and surface

Visual craft concepts for type hierarchy, perceptual colour systems, surface depth, and responsive spatial discipline.

### Type scale

**Meaning.** A deliberate, finite set of font sizes and line-height pairings—usually following a consistent ratio or stepped progression—that establishes clear typographic hierarchy across an interface.

**Use.** Design systems, editorial layouts, dashboards, marketing pages, and auditing interfaces that accumulate arbitrary one-off font sizes.

**Ask.** Can a reader tell heading, subheading, body, and metadata apart at a glance using a small number of repeatable steps, or do sizes drift by 1–2 px everywhere?

**Moves.** Limit the interface to a named scale (for example display, title, section, body, caption), pair each size with an explicit line height and weight, and avoid inventing intermediate sizes for single components.

**Verify.** Audit computed `font-size` values across a full flow; check that every distinct visual role maps cleanly to a token on the scale.

**Adjacent.** Visual hierarchy, vertical rhythm, design tokens, optical sizing.

### Measure (line length)

**Meaning.** The horizontal width of a block of running text, typically measured in characters per line (`ch`), which strongly affects reading speed and eye-tracking comfort.

**Use.** Long-form readers, documentation, settings descriptions, articles, modals, and wide desktop screens where unconstrained text stretches across the viewport.

**Ask.** Do lines run so wide that the eye loses its place returning to the next line, or so narrow that sentences break awkwardly every few words?

**Moves.** Constrain prose containers to roughly 55–75 characters (`60ch–72ch` for Latin text, ~32–42 CJK characters per line) and increase line height slightly when wider measures are unavoidable.

**Verify.** Resize from narrow mobile to ultrawide desktop and measure rendered characters per line in every prose container.

**Adjacent.** Vertical rhythm, readability, whitespace, fluid type and spacing.

### Tracking and kerning

**Meaning.** Tracking adjusts uniform letter-spacing across a run of text, while kerning adjusts the optical space between specific pairs of adjacent glyphs.

**Use.** Display headlines, uppercase overlines, tight UI badges, tabular data, and custom brand typography.

**Ask.** Do large headings feel loose and airy while small uppercase labels feel cramped and muddy?

**Moves.** Tighten tracking slightly on large display headings (for example `-0.02em` to `-0.03em`), open tracking slightly on small uppercase labels (`+0.04em` to `+0.08em`), and leave `font-kerning: normal` enabled for proportional body type.

**Verify.** Inspect display titles, body paragraphs, and small caps at 1× and 2× DPR for uneven gaps or colliding letter pairs.

**Adjacent.** Optical sizing, typographic overshoot, tabular numerals, type scale.

### Optical sizing

**Meaning.** Adjusting glyph proportions—stroke contrast, counter openness, spacing, and x-height—according to the physical size at which text is rendered, rather than linearly scaling a single outline.

**Use.** Variable fonts (`opsz`), small captions and dense UI labels, and large editorial display headlines.

**Ask.** Do small labels look fragile and thin while huge headlines look heavy and clumsy because the same static glyph outline was simply scaled up or down?

**Moves.** Use fonts with an optical size axis (`font-optical-sizing: auto`) or pair dedicated display and text cuts so small sizes stay sturdy and legible while large sizes gain refinement.

**Verify.** Compare 12 px captions and 48 px headings side by side at real reading distance; confirm small glyphs keep open counters and crisp strokes.

**Adjacent.** Tracking and kerning, readable text at distance (legibility), dynamic type and text expansion.

### Typographic overshoot

**Meaning.** Extending curved or pointed letterforms (such as `O`, `S`, `A`) and circular icons slightly past the flat baseline or cap line so they appear optically aligned with flat-edged shapes.

**Use.** Typeface selection, icon grids, lockups combining icons with text, and custom geometric badges or buttons.

**Ask.** Do circles or rounded glyphs look subtly smaller or recessed next to square elements of the exact same mathematical height?

**Moves.** Give circular icons and curved shapes a small optical allowance (often 2–5% past the square bounding box) inside icon grids and rely on well-hinted typefaces rather than forcing geometric bounding-box alignment.

**Verify.** Place circular and square icons or `O` and `H` characters side by side at UI sizes and verify they look equal in height by eye.

**Adjacent.** Optical alignment, baseline alignment, visual hierarchy.

### Baseline alignment

**Meaning.** Aligning mixed sizes of text—such as a large KPI number next to its unit, or a heading beside a timestamp—along the shared invisible line on which characters sit, rather than centering their outer boxes.

**Use.** Stat cards, form rows, inline metadata, tables, headers with badges, and bilingual CJK/Latin UI.

**Ask.** Do numbers, units, and labels on the same horizontal row appear to float unevenly because box-centering ignored their actual text baselines?

**Moves.** Use `align-items: baseline` for mixed-size text pairs on a single row, and adjust CJK/Latin fallback font metrics or small vertical offsets where script baselines diverge.

**Verify.** Draw a horizontal guide across stat values, labels, and inline timestamps; confirm characters sit cleanly on one shared visual line.

**Adjacent.** Optical alignment, typographic overshoot, tabular numerals, vertical rhythm.

### Text wrap balance and widows/orphans

**Meaning.** Controlling line breaks so headings split evenly across lines (`text-wrap: balance`) and paragraphs avoid leaving a lonely single word on the final line (widow/orphan).

**Use.** Card titles, hero headlines, modal titles, narrow callouts, empty states, and Chinese/English editorial summaries.

**Ask.** Do two-line titles leave a single dangling word on the second line while the first line is packed full?

**Moves.** Apply `text-wrap: balance` to short headings and `text-wrap: pretty` to body paragraphs where supported, and rewrite overly tight titles rather than inserting fragile hard `<br>` breaks.

**Verify.** Test titles across desktop, tablet, and narrow mobile widths—including translated strings—to confirm natural line breaks without awkward single-word tails.

**Adjacent.** Measure (line length), vertical rhythm, microcopy, localization.

### Vertical rhythm

**Meaning.** Establishing a consistent vertical cadence across line heights, paragraph gaps, and section spacing so stacked content feels calm, predictable, and easy to scan.

**Use.** Multi-section articles, settings pages, forms, documentation, and complex cards with mixed headings, lists, and metadata.

**Ask.** Are gaps between headings, paragraphs, and unrelated sections arbitrary, making it unclear which heading belongs to which block?

**Moves.** Derive vertical spacing from a small base step (such as a 4 px or 8 px scale), ensure space above a heading is noticeably larger than the space between the heading and its content (law of proximity), and keep section gaps larger than intra-section gaps.

**Verify.** Inspect spacing ratios on a full scrolled page; every heading should visually bind to the content below it rather than floating midway between blocks.

**Adjacent.** Gestalt principles, dividers vs spacing, type scale, visual hierarchy.

### Perceptual uniformity (OKLCH)

**Meaning.** Working in a colour space such as OKLCH where equal numeric changes in lightness or chroma correspond to roughly equal perceived changes to the human eye across all hues.

**Use.** Building colour ramps, status palettes, data visualizations, dark/light themes, and programmatic accent generation.

**Ask.** Does yellow look blindingly bright while blue looks muddy and dark even though both share the same HSL lightness value?

**Moves.** Define ramps and semantic accents in OKLCH so steps across hues maintain consistent perceived lightness and predictable WCAG contrast ratios.

**Verify.** Convert a multi-hue badge or chart palette to greyscale (or check contrast ratios against the same background) and confirm equal-level tokens hold uniform visual weight.

**Adjacent.** Semantic colour tokens and neutral ramps, colour independence, dark mode elevation.

### Semantic colour tokens and neutral ramps

**Meaning.** Separating raw palette scales (an ordered neutral ramp from canvas to ink plus hue scales) from role-based semantic tokens (`--bg-surface`, `--ink-muted`, `--border-subtle`, `--status-danger`) that express intent.

**Use.** Any UI supporting theming, dark mode, status indicators, or multi-component consistency.

**Ask.** Are raw hex codes scattered across components so changing a surface or adding dark mode requires hunting through hundreds of files?

**Moves.** Build an explicit neutral ramp (typically 9–12 steps) and map components strictly to semantic role tokens; keep accent colours disciplined (such as a restrained 60-30-10 balance) so accents signal action or state rather than noise.

**Verify.** Toggle light/dark or high-contrast themes and confirm every surface, border, text tier, and state updates coherently without hardcoded colour leaks.

**Adjacent.** Design tokens, tinted neutrals, perceptual uniformity (OKLCH), dark mode elevation.

### Tinted neutrals

**Meaning.** Infusing neutral greys, backgrounds, and ink tones with a very subtle undertone (warm stone, cool slate, or brand hue) instead of using sterile pure black `#000000` and pure neutral greys.

**Use.** Editorial apps, dark modes, productivity workspaces, and brand-distinct interfaces seeking warmth or visual cohesion without loud colours.

**Ask.** Do the greys feel harsh, clinical, or detached from the primary accent colour?

**Moves.** Shift neutral canvas, surface, border, and ink tokens by a tiny chroma (for example OKLCH chroma `0.005–0.015`) toward a warm or cool hue, and verify that tinted text still clears contrast targets.

**Verify.** Compare the palette under both light and dark modes; neutrals should harmonize with the accent without reading as obviously coloured.

**Adjacent.** Semantic colour tokens and neutral ramps, dark mode elevation, perceptual uniformity (OKLCH).

### Dark mode elevation

**Meaning.** Representing surface depth in dark interfaces primarily through progressively lighter background luminance and subtle crisp borders, because dark drop shadows barely read against dark canvases.

**Use.** Dark themes for modals, popovers, dropdowns, cards, sticky headers, and nested panels.

**Ask.** Do popovers and cards melt into the background in dark mode because the interface relied only on black drop shadows carried over from light mode?

**Moves.** Step elevated dark surfaces slightly lighter than the base canvas, add low-opacity light hairline borders or top inset highlights, and reserve heavier shadows for floating layers over mixed content.

**Verify.** Inspect stacked surfaces (canvas → card → popover → modal) in dark mode on a low-brightness display; each layer boundary should remain unmistakable.

**Adjacent.** Elevation scale and layered shadows, tinted neutrals, semantic colour tokens and neutral ramps.

### Elevation scale and layered shadows

**Meaning.** A small, ordered set of surface depth levels (ground, raised card, sticky bar, popover, modal) using multi-layered soft shadows (a tight contact shadow plus a broader ambient shadow) rather than one harsh blur.

**Use.** Cards, menus, drawers, floating toolbars, modals, and drag-and-drop lifted states.

**Ask.** Are shadows arbitrary across components, or do floating elements look muddy and detached because a single heavy drop shadow was used?

**Moves.** Define 3–5 elevation tokens, combine a small dark contact shadow with a wider low-opacity ambient shadow, and decide deliberately between hairline borders and shadows rather than stacking both unnecessarily.

**Verify.** Compare resting, hovered, dragged, and modal layers side by side; depth ordering should feel physically plausible and consistent across screens.

**Adjacent.** Dark mode elevation, dividers vs spacing, overlays and scrims.

### Corner smoothing (squircles)

**Meaning.** Rounding corners with continuous curvature transitions (superellipses / squircles) rather than abrupt circular arcs where straight edges meet a quarter-circle.

**Use.** App icons, primary cards, hardware-inspired surfaces, buttons, and high-craft native or web interfaces.

**Ask.** Do rounded corners look subtly pinched or abrupt where the straight edge transitions into the arc?

**Moves.** Use platform-native continuous corner curves where available (`corner-shape`, SwiftUI `.continuous`, SVG paths for icons) and pair with concentric radius math for nested shapes.

**Verify.** Inspect large rounded cards and icons at 2× zoom; curvature should accelerate smoothly out of the straight edge without a visible seam.

**Adjacent.** Concentric radius, optical alignment, visual hierarchy.

### Overlays and scrims

**Meaning.** Semi-transparent dimming layers or subtle directional gradients placed behind modals, drawers, or text-over-image captions to guarantee legibility and separate foreground focus from background context.

**Use.** Modals, bottom sheets, navigation drawers, image cards with overlaid headlines, and hero banners.

**Ask.** Does white text disappear whenever a bright photograph passes behind it, or does a modal compete visually with active controls underneath?

**Moves.** Add a subtle scrim gradient behind text placed over arbitrary photography (darkening only the text band, not the whole photo), and use backdrop dimming on modal overlays to signal blocked background interaction.

**Verify.** Test image cards against pure white, pure black, and busy high-contrast photos; overlaid text must pass contrast checks in every case.

**Adjacent.** Focus management and focus traps, elevation scale and layered shadows, visual hierarchy.

### Dividers vs spacing

**Meaning.** Choosing between explicit hairline rules and open whitespace (or subtle surface stepping) to separate groups of content without cluttering the interface with redundant boxes.

**Use.** Lists, settings panels, sidebars, dashboards, tables, and dense card layouts.

**Ask.** Is every element trapped inside both a border, a divider, and generous padding when whitespace or a single hairline alone would be cleaner?

**Moves.** Start with proximity and whitespace to group related items; introduce subtle hairline dividers only when dense rows need horizontal scan guides or adjacent groups share the same surface.

**Verify.** Temporarily hide borders/dividers in devtools and check which groupings still read clearly; keep only the lines that actually reduce scanning effort.

**Adjacent.** Vertical rhythm, Gestalt principles, information density, squint test.

### Squint test

**Meaning.** Blurring your vision (or zooming out / applying a Gaussian blur) to verify whether the intended visual hierarchy, focal point, and grouping still read without relying on text details.

**Use.** Layout reviews, design QA, landing pages, dashboards, and diagnosing screens that feel busy or flat.

**Ask.** When you blur the screen until text is illegible, do the primary action, main heading, and logical sections still stand out in the right order?

**Moves.** Step back or apply a quick blur overlay during review; reduce competing accents, unify secondary controls, and widen spacing between distinct regions if everything merges into uniform grey noise.

**Verify.** Run a blurred screenshot check before shipping major layouts; one clear primary focal area and distinct content zones should remain obvious.

**Adjacent.** Visual hierarchy, information density, dividers vs spacing, Gestalt principles.

### Container queries

**Meaning.** Adapting a component's layout, density, or typography to the width of its parent container (`@container`) rather than to the entire browser viewport.

**Use.** Reusable cards, sidebars, split panes, dashboards, embeds, and widgets that appear in both narrow columns and wide main regions.

**Ask.** Does a component break or wrap awkwardly when placed inside a narrow sidebar on a wide desktop monitor because its responsive rules only checked viewport breakpoints?

**Moves.** Mark layout slots as query containers and write component layout switches against container size so components remain self-contained across grid configurations.

**Verify.** Render the same component inside a 320 px drawer, a 520 px split pane, and a 960 px main column on the same desktop viewport and confirm clean adaptation in each.

**Adjacent.** Fluid type and spacing, zoom and reflow, layout shift.

### Thumb zone

**Meaning.** The arc on a handheld touchscreen that a user can comfortably reach with one thumb without shifting grip or using a second hand.

**Use.** Mobile navigation bars, primary mobile CTAs, bottom sheets, quick actions, and destructive buttons on phones.

**Ask.** Are the most frequent mobile actions pinned to the hard-to-reach top corners while destructive actions sit right under the resting thumb?

**Moves.** Place primary navigation, search triggers, and frequent actions in the lower reachable arc (bottom bar / bottom sheet), keep destructive controls away from accidental thumb brushes, and respect bottom safe areas.

**Verify.** Test key flows one-handed on a real phone; frequent actions should require no grip change and trigger zero accidental taps.

**Adjacent.** Fitts's law, hit target size, safe area / overscan.

### Pixel snapping

**Meaning.** Aligning crisp UI edges, icons, hairlines, and transformed elements to physical device pixel boundaries so lines render sharp instead of blurry or shimmering.

**Use.** 1 px hairline borders, crisp SVG icons, sticky headers, canvas/WebGL HUDs, and fractional CSS transforms.

**Ask.** Do borders look inconsistently thick, or do icons and text look subtly fuzzy after a CSS transform or fractional flex calculation?

**Moves.** Align SVG strokes to pixel grids (or half-pixels on 1× displays), round layout coordinates used in JS-driven positioning to device pixels (`Math.round(v * dpr) / dpr`), and avoid leaving static resting elements on sub-pixel `translate` values.

**Verify.** Inspect icons, table rules, and transformed panels on both 1× and 2× displays for even stroke weights and sharp edges.

**Adjacent.** Optical alignment, hairline borders, temporal stability / flicker.
