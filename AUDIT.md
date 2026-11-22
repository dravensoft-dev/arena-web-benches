# AUDIT

**The work list the benches hand to Arena.** [`CLAUDE.md`](./CLAUDE.md) states the rule this file
exists to serve: a defect found in a bench is Arena's, it is not fixed here, and it is written down
here. Each open entry is written to be picked up in the Arena repository and corrected there
without reopening this one: it names the Arena source to change, what that source does, what it
should do, how to reproduce it, and which check closes it.

Every entry is a claim about Arena as it stands. One that stops being true is deleted rather than
amended, and nothing here records what a value was, which change moved it, or what a run reported
before.

## How an entry is written

An open entry carries every one of these, in this order, and an entry missing one is not yet a
finding:

- **In Arena**: the source file and the exported function, rule, role or member to change. A file
  and a name, never a line number, because a line moves with every commit and a name does not.
- **What it does**: what Arena does, with the exact text it prints where it prints one.
- **What it should do**: what the contract says, and which contract file says it.
- **Reproduce**: the smallest input and command that shows it, runnable from an Arena checkout or
  from a bench.
- **Benches**: which benches show it, and whether both halves of each pair do. A pair that
  disagrees is a different and sharper finding than a pair that agrees.
- **Correction**: the change to make in Arena. Where there is more than one honest correction, each
  is named with what it costs, and the first is the one the benches would take.
- **Closed when**: the check that shows the correction landed, read from a bench rebuilt against it.
- **The bench**: what the bench does about it, which is normally nothing. A bench that works around
  a defect has stopped measuring it, so a workaround is part of the finding and not a footnote.

An entry naming a bench's own palette, ramp, level or unused component is not a finding; that cut
is in [`CLAUDE.md`](./CLAUDE.md).

## The measurement

Every half is read with `bun run report`, which runs `arena build`, `arena check`, `arena audit`
and `arena usage` over `src` and `design`, against Arena develop at `b8cf9b60`, the pre-release of
14.0.0, which `bun scripts/vendor.ts` packs into `vendor/` under the package version 13.0.0. The
two halves of every pair agree on both figures below, which is the claim the paired mock exists to
test.

| Product | Components drawn | Parts the plugin paints |
|---|---|---|
| Calendly | 21 | 5 |
| ClickUp | 40 | 14 |
| Duolingo | 10 | 4 |
| Etsy | 27 | 2 |
| Grafana | 29 | 0 |
| Instagram | 17 | 7 |
| Notion | 28 | 12 |
| Superhuman | 20 | 0 |

**Every one of the hundred components Arena ships is drawn by at least one pair**, in both of its
halves, so no component reaches a release without a bench having asked for it in each layer.

Thirty-nine distinct parts are painted by hand across the six plugins that paint any. No bench
reports a raw colour, a bare length, a role read without its level, a rule reaching into an
`arena-` class, or a declaration restating what the slot it selects already paints. Three plugin
rules reach nothing the half draws, Duolingo's `input.field`, `input.label` and `menu.item`, and
`arena usage` names them. ClickUp fills its status tags and board column heads from the hue
channels a `colorId` hands over, and Instagram sets a destructive menu row apart through
`data-arena-destructive` on `menu.item`.

**Fifteen of the sixteen build.** `build` runs `arena audit --strict=audit` first, and no half
reports a finding. React Grafana passes its audit and compiles, and `next build` then stops with
`SecurityFatalError`, the advisory gate of Next.js 16.4.3. The gate is the bundler's and not
Arena's, and the pin is this repository's plumbing.

**Every half answers every role the kernel asks for.** `arena build` stops on no unanswered role
in any half. Every half leaves the same nineteen roles to Arena's default, and `arena build` names
them: `bw-focus`, `edge-focus`, `edge-invalid`, `edge-mark`, `edge-selected`, `fade-disabled`,
`fill-mark`, `fill-marker`, `fill-selected`, `fill-tile`, `fill-tip`, `gap-focus`, `ink-invalid`,
`ink-on-mark`, `ink-selected`, `ink-tip`, `mix-hover`, `mix-pressed` and `overlay-scrim`. Every half
answers the control and knob roles: Calendly and Etsy from their catalogue entries, Duolingo in its
own palette, and the other five with the default plugin's answers. Grafana sets its links in its
secondary, which holds 4.5:1 at the body level.
Every other half keeps its links in the body ink: Calendly's, ClickUp's and Instagram's primary does
not hold 4.5:1 there, and Notion, Etsy, Duolingo and Superhuman set links as prose. Calendly,
ClickUp, Instagram and Superhuman colour the text action of a toast in their primary and Grafana in
its secondary. Notion marks its selected tab in the heading ink through `edge-tab-selected`, and
every other half keeps the primary.

**Every glyph is an `ArenaIcon`.** No half links Phosphor's web font, and every glyph a half draws
comes from the `icons-<hash>.svg` sprite `arena build` writes, handed over through
`ArenaIconsProvider` or `provideArenaIcons`. Both halves of every pair write the same sprite,
and `arena check` prints no `[glyph]` line in any half.

**A native click reaches the page alike in both layers.** Every half binds an Arena component's
activation as `activate` (`onActivate`) and its value as `valueChange` (`onValueChange`), and binds
`click` and `change` only on native elements. In a scene drawn with the same pack, one click on the
body of a card that is not interactive reaches a `document` listener once in each layer, and a click
on an `ArenaButton`, an `ArenaCheckbox`'s label or an interactive card reports the same document
clicks, `change` events and component events in React as in Angular.

**Every screen draws alike in both halves.** Each screen of each pair, at 1920x1080 and 390x844 in
both themes, gives the same figures in React and in Angular once it settles. Superhuman's React
half hands `ArenaSideNavItem` its `badge` as a string, so React draws no counter where Angular draws
four; the difference is the bench's own markup and not the layers.

**Superhuman's plugin carries no rule.** Its side nav rows are answered by `pad-nav-row-y`
and Etsy's band by `pad-band-y`, so those two decisions are roles and not sheets.

**Grafana's plugin carries no rule at all.** Every decision that console makes is a role it
answers, which is the strongest reading the bench has produced: a register can be a set of answers
rather than a sheet.

## Open findings

Ordered by how much an adopter loses: a control drawn other than the contract says first, then the
pages that send an adopter to guess or to try twice, then the sentences that are imprecise without
breaking anything. At equal weight a page comes before the code.

### A control height is called a floor, and ArenaButton draws it as a ceiling

Kind: code

- **In Arena**: the rule `.arena-button__root` in `css/components/arena-button.css` of both
  packages, generated from the manifest of ArenaButton, and the other control sheets that set the
  control token as `height`; the promise is in `skills/design/references/tokens/markup/units.md`,
  paragraph "Space, radii, borders and rings are `px` on purpose", and in
  `contracts/design/TokenTypes.md`, paragraph "What `fixed` does not mean is that the control never
  grows".
- **What it does**: `units.md` says "A button holding larger text grows taller by its content and
  never shorter than its token." `ArenaButton` sets
  `height: var(--arena-size-control-h, var(--size-md-control-h))`, 40px, and no `min-height`. With
  the browser's default text size at 32px and a label that wraps in a 300px column, the box stays
  40px and its `scrollHeight` is 102, so the label is cut.
- **What it should do**: `contracts/design/TokenTypes.md` says "`dz-ctl-h` is a floor the content
  grows past, never a height the text is fitted into", so the button sets the token as `min-height`
  and grows with its content.
- **Reproduce**: a project of either layer with `<ArenaButton>A label that is longer than one line
  of text</ArenaButton>` in a 300px column, in Chromium with `default_font_size` 32 in the profile
  preferences. `getBoundingClientRect().height` is 40 and `scrollHeight` is 102; at the default 16
  they are 40 and 38.
- **Benches**: Etsy, in a throwaway project of each layer; the rule is the same text in both
  packages. Calendar, confirm-dialog, slider, number-field, switch, stepper, toast, alert,
  file-input, icon-button, pagination, pin-input, sheet, select, input, split-button, tag and
  tree-view also set the control token as `height`, and only the button is measured with a wrapped
  label.
- **Correction**: code first, because a page saying the opposite would have to rewrite the contract
  too. Each control sheet that sets the control token as `height` sets it as `min-height`, so a
  wrapped label grows the box. The other honest correction rewrites `units.md` and `TokenTypes.md`
  to say a control keeps its token height and its label stays on one line, which gives up the floor
  the contract argues for.
- **Closed when**: the reproduction prints a height at or above `scrollHeight` with the label
  wrapped at a default text size of 32px, in both layers.
- **The bench**: nothing.

### The slot and state contrast is credited to `arena build`, and `arena check` prints it

Kind: documentation

- **In Arena**: `skills/design/references/color-slots.md`, section "What the build measures";
  `skills/design/references/tokens/plugin/states.md`, paragraph "What the default plugin answers,
  and why"; `skills/design/references/style-kernel.md`, section "The loop".
- **What it does**: `color-slots.md` says "`arena build` measures the slot pairs in every palette"
  and "The build measures the root plugin and every later one ... Each is a report, the build goes
  on, and `--strict=contrast` holds it." `states.md` says "`arena build` reports a state pair that
  falls under its floor". `arena build` prints only `arena build: 59 report(s): arena check names
  them`, and `arena build --strict=contrast` exits 2 with `arena build: --strict is not a flag of
  arena build; a build holds no report; `arena check --strict` holds the ones it counts`. The lines
  themselves come from `arena check`. The checklist of "The loop" runs `arena build` and
  `arena audit` and never `arena check`, so an adopter who follows it reads no contrast line.
- **What it should do**: each page names the command that prints the measurement and holds it,
  as `skills/design/references/cli.md` already does for `arena check`.
- **Reproduce**: in a project with the default plugin copied to `design/one/`, add a later plugin
  `design/alt` answering `menus-destructive-item-ink-rest` with `{ink-muted}` and
  `menus-destructive-item-fill-rest` with `{fill-mark}`. `arena build --src src --src design`
  prints the count, `arena check --src src --src design` prints the `dark, style plugin alt:` and
  `light, style plugin alt:` lines, `arena build --strict=contrast` exits 2 and
  `arena check --strict=contrast` exits 1.
- **Benches**: Instagram and ClickUp, both halves alike; ClickUp's `arena build` prints the count
  of 59 and its `arena check` prints the 51 contrast lines. The command is one program in both
  layers.
- **Correction**: in `color-slots.md` write "`arena check` measures the slot pairs in every
  palette." and "`arena check` measures the root plugin and every later one, and `--strict=contrast`
  holds each report." In `states.md` write "`arena check` reports a state pair that falls under its
  floor." Add to the checklist of "The loop" the step "Run `arena check` and read every contrast
  line it prints." The code correction makes `arena build` print the lines, at the cost of the one
  count the build prints.
- **Closed when**: none of the three pages gives the measurement to `arena build`, and the loop
  runs `arena check`.
- **The bench**: nothing. The `report` script of every half runs `arena check`, so the lines reach
  it.

### The style kernel sends a plugin author to a role list that holds a third of the roles

Kind: documentation

- **In Arena**: `skills/design/references/style-kernel.md`, section "The two rules that decide
  everything else", paragraph "Each role draws from one scale, or from none";
  `skills/design/references/tokens/plugin/index.md`, its opening paragraph.
- **What it does**: `style-kernel.md` says "[`tokens/plugin/index.md`] lists the roles by task,
  with the type and the scale beside each." That page links six task pages holding 99 roles. The
  other 183 roles of `arena.tokens.json`, among them `fill-control`, `fill-knob` and every `size-*`,
  sit only on `tokens/components/*`, which neither page names. The kernel says the root plugin
  answers 242 roles, and 160 of them are on the component pages. `arena build` prints
  `the root style plugin does not answer fill-control` and names no page.
- **What it should do**: the two pages a plugin author reads say where every role a root plugin
  answers is listed. `skills/design/references/tokens/index.md` names `components/index.md`, and the
  kernel does not.
- **Reproduce**: delete `fill-control` and `fill-knob` from a half's `plugin.tokens.json` and run
  `arena build --src src --src design`; it prints the unanswered-role line for each and no page.
  `grep -n components skills/design/references/tokens/plugin/index.md` in an Arena checkout prints
  nothing.
- **Benches**: every pair stops on the same six roles in both halves (`fill-control`,
  `fill-control-on`, `fill-knob`, `fill-knob-off`, `ink-knob`, `ink-knob-off`). Calendly and ClickUp
  reach their page only through `tokens/index.md`, never from the kernel.
- **Correction**: in `style-kernel.md` write "`tokens/plugin/index.md` lists the roles by task, and
  `tokens/components/index.md` lists the roles a component reads." In `tokens/plugin/index.md` add
  "A role a component reads, such as `--fill-control` or `--fill-knob`, sits on the component pages,
  and your root plugin answers it too." The code correction prints the page of each unanswered role
  in `arena build`, at the cost of a role-to-page map in the CLI.
- **Closed when**: both pages name `tokens/components/index.md`, and a reader holding only the
  `arena build` line for `fill-control` and the kernel reaches
  `tokens/components/controls-and-marks.md` in two reads.
- **The bench**: nothing. Each half answers the six roles as the measurement says.

### Three Angular prompts tell the adopter to import a CDK sheet the package sheet already carries

Kind: documentation

- **In Arena**: the opening paragraph of
  `frameworks/angular/components/navigation/arena-menu/ArenaMenu.prompt.md`,
  `frameworks/angular/components/feedback/arena-tooltip/ArenaTooltip.prompt.md` and
  `frameworks/angular/components/feedback/arena-popover/ArenaPopover.prompt.md`, which the MCP serves
  from its corpus and the router sends an adopter to.
- **What it does**: ArenaMenu says "Without a single import of `frameworks/angular/theme/arena-cdk.css`
  in the app, the panel renders unpositioned." ArenaTooltip says "The app must import
  `frameworks/angular/theme/arena-cdk.css` once, or the bubble renders unpositioned." ArenaPopover
  says "The app must import `@dravensoft/arena-angular/css/arena-cdk.css` once".
  `skills/design/references/install.md`, "How do I import the stylesheets in Angular?", says
  "`arena.package.generated.css` carries the rules of `css/arena-cdk.css` ... Write the import
  yourself only under `--no-import`". The first path exists in an Arena checkout and in no package.
- **What it should do**: the three prompts give the one instruction `install.md` gives.
- **Reproduce**: an Angular project that runs `arena init` and `arena build` and imports only
  `arena.package.generated.css` and `arena.generated.css`. ArenaMenu, ArenaPopover and ArenaTooltip
  place their panels at 1920x1080 and 390x844, left to right and right to left, with no
  `arena-cdk.css` import.
- **Benches**: Superhuman; its Angular half imports no CDK sheet and its panels place. React has no
  such sheet.
- **Correction**: replace the import sentence of each prompt with "The package sheet
  `arena.package.generated.css` carries the CDK overlay rules, so a project that runs `arena build`
  imports nothing more. A project under `--no-import` imports
  `@dravensoft/arena-angular/css/arena-cdk.css` once."
- **Closed when**: `grep -rn "frameworks/angular/theme/arena-cdk.css" frameworks/angular/components`
  finds nothing and the three prompts agree with `install.md`.
- **The bench**: nothing.

### The tick of a checkbox of your own has a colour and no recipe

Kind: documentation

- **In Arena**: `skills/design/references/tokens/markup/states.md`, the paragraph "A control of
  yours that is a checkbox or a switch reads what ArenaCheckbox and ArenaSwitch read".
- **What it does**: the page says "The tick of a checkbox takes `--emphasis-primary-ink`." and gives
  no example of the tick, its size or its stroke. A tick drawn with `border-width: 0 2px 2px 0`
  prints `a bare pixel length (raw-value)`, and no page says which token holds the stroke of a mark.
- **What it should do**: a checkbox of one's own in markup, as the page gives for the toggle, with
  the tick sized through tokens.
- **Reproduce**: `.own-check:checked::after { content: ""; border: solid var(--emphasis-primary-ink);
  border-width: 0 2px 2px 0 }`, then `arena audit --src src`; the finding appears. Writing
  `0 var(--bw-strong) var(--bw-strong) 0` with `width: var(--sp-1)` and `height: var(--sp-2)`
  removes it.
- **Benches**: Duolingo, in a throwaway project of both layers. Its halves draw their checkbox with
  `ArenaCheckbox`.
- **Correction**: after the paragraph add "A checkbox of yours hides the native box with
  `appearance: none`, fills it with `--fill-control`, and draws the tick in `--emphasis-primary-ink`
  with `border-width: 0 var(--bw-strong) var(--bw-strong) 0`." The stroke is the scale step and not
  `--bw-control`, which a plugin may answer as 0.
- **Closed when**: the example on the page passes `arena audit` and draws a tick in both layers.
- **The bench**: nothing.

### `arena_find` does not return the page of a role asked for by its name

Kind: documentation

- **In Arena**: `skills/design/references/mcp.md`, the row for `arena_find`.
- **What it does**: `arena_find {"query":"fill-control"}` returns
  `arena://component/ArenaSegmentedControl`, `arena://reference/tokens/plugin/states` and four
  `arena://family/*` documents, and not `arena://reference/tokens/components/controls-and-marks`,
  whose table holds `--fill-control`. `--fill-control` returns the same. The page says the tool
  finds "Which documents answer a question, by words in their name and their opening", and a role
  table is in neither.
- **What it should do**: `mcp.md` says what `arena_find` does not index, so a reader holding a role
  name from `arena build` knows where to read it.
- **Reproduce**: from inside a half, start the stdio server of the package and call `arena_find`
  with `{"query":"fill-control"}`; the page of the role is not in the list.
- **Benches**: found from Calendly; every half whose `arena build` names an unanswered role meets
  it, and the server is one program in both layers.
- **Correction**: add under the tool table "`arena_find` matches the words of a name and an opening,
  and leaves the rows of a role table out. Read `arena://reference/tokens/components` for a role a
  component reads." The code correction indexes role names from `arena.tokens.json`, at the cost of a
  second list to keep current.
- **Closed when**: `mcp.md` says what `arena_find` leaves out and names the page of the component
  roles.
- **The bench**: nothing.

### `layers.md` places the Angular panel under the toast step, and both layers open it in the top layer

Kind: documentation

- **In Arena**: `skills/design/references/tokens/markup/layers.md`, paragraph "Arena's anchored
  panels stack on their own rules", and the `--z-dropdown` row of its table.
- **What it does**: the page says "In Angular, those five components place their panel in the CDK
  overlay pane, which sits just under `--z-toast` and above every other step", and the row says "a
  panel in an overlay pane stacks just under the toast step". In an Angular project on CDK 22.2.4
  the panel of ArenaMenu sits in `div.cdk-overlay-popover` with `popover="manual"`, open in the top
  layer, and `document.elementFromPoint` on a menu row under a fixed layer at `z-index: 99999`
  returns the row.
- **What it should do**: one account of the stacking for both layers, since each opens the panel in
  the top layer.
- **Reproduce**: an Angular project with `<arena-menu [items]="items"><arena-button
  trigger>Open</arena-button></arena-menu>` and a sibling `position: fixed; top: 80px; z-index:
  99999; min-height: 400px`. Open the menu and read `document.elementFromPoint` at the centre of a
  row; it returns the row, whose ancestors carry `[popover=manual]`.
- **Benches**: Duolingo, in a throwaway Angular project; its halves draw no menu.
- **Correction**: in the paragraph write "In both layers those five components open their panel in
  the top layer, so no `z-index` of yours reaches above it." In the `--z-dropdown` row drop the
  clause about an overlay pane under the toast step.
- **Closed when**: neither sentence places an overlay pane under `--z-toast`, and the reproduction
  matches the page in both layers.
- **The bench**: nothing.

### "A number is the 4px grid" is false for a half step, and its own example is one

Kind: documentation

- **In Arena**: `skills/design/references/tokens/scales/spacing-radius-border.md`, the paragraph "A
  number is the 4px grid"; `skills/design/references/tokens/markup/space-and-layout.md`, "A number
  is the grid, and a role is a decision".
- **What it does**: the first page says "`p-7` or `gap-1.5` is its number times `--sp-1`, so every
  multiple lands on the grid, named step or not." With Tailwind 4 and `css/tailwind-theme.css`,
  `gap-1.5` compiles to `calc(var(--sp-1) * 1.5)`, 6px, and `p-0.5` to 2px. The second page says a
  number is "on the 4px grid whether or not the number names a step".
- **What it should do**: the pages say which numbers land on the grid: a whole number does, and a
  half step lands between two lines.
- **Reproduce**: a project with Tailwind 4, `@import 'tailwindcss'; @import
  '@dravensoft/arena-react/css/tailwind-theme.css';` and a source holding `p-7 gap-1.5 p-0.5
  gap-2.5`; the output gives 28px, 6px, 2px and 10px.
- **Benches**: Grafana, in a throwaway project of both layers. The Grafana halves write only
  `var(--sp-*)` steps, all on the grid.
- **Correction**: in both pages write "A whole number is that many 4px steps, so `p-7` is 28px. A
  half step such as `gap-1.5` is 6px and sits between two grid lines." The code correction removes
  half steps from the theme, at the cost of every half step an adopter writes.
- **Closed when**: both pages name the half step as off the grid.
- **The bench**: nothing.

### `states.md` names `bg-selected` bare, and `arena audit` refuses it bare

Kind: documentation

- **In Arena**: `skills/design/references/tokens/markup/states.md`, the paragraph "Thirteen roles
  answer the states of a control".
- **What it does**: "Focus, selection and invalidity reach utilities through `ring-edge-focus`,
  `outline-edge-focus`, `bg-selected`, `text-ink-selected` ..." A class `bg-selected` in markup
  prints `` `bg-selected` reads fill-selected without its level, so it paints at full strength.
  Write `bg-selected/(--level-accent-soft-primary)` (missing-level)``. The table of the same page
  gives the levelled form under "combines with", and the paragraph does not.
- **What it should do**: the paragraph names the form `arena audit` accepts, as
  `surfaces-and-text.md` does for the ink roles.
- **Reproduce**: `<div className="bg-selected">` in `src/App.tsx`, then `arena audit --src src`.
- **Benches**: Instagram and Duolingo, each in a throwaway project of both layers, where a bare
  `text-ink-muted` gives the same report with its level.
- **Correction**: in the paragraph write `bg-selected/(--level-accent-soft-primary)` where it
  names `bg-selected`.
- **Closed when**: a copy of each class the paragraph names passes `arena audit` with no
  `missing-level` report.
- **The bench**: nothing.

### The toggle example of `states.md` draws the field edge at 1px, where `edges.md` reads `--bw-field`

Kind: documentation

- **In Arena**: `skills/design/references/tokens/markup/states.md`, section "A toggle that shows
  every state", the second code block.
- **What it does**: the field reads `class="arena-invalid arena-focus border border-edge-field"`.
  The `border` utility is 1px, so the edge ignores the `--bw-field` a plugin answers and the width
  `prefers-contrast` raises. `skills/design/references/tokens/markup/edges.md` gives the field edge
  as `border-edge-field border-[length:var(--bw-field)]` and says a border takes a role for its
  width, never a length you chose.
- **What it should do**: the example draws the width the plugin answers, as `edges.md` does.
- **Reproduce**: in a Tailwind 4 project with `tailwind-theme.css`, answer `bw-field` as `3px`,
  render the block and read `getComputedStyle(input).borderTopWidth`; it gives 1px, and the
  `edges.md` form gives 3px.
- **Benches**: Notion, in a throwaway project of both layers; the two packages carry the same CSS.
- **Correction**: write `class="arena-invalid arena-focus border-edge-field
  border-[length:var(--bw-field)]"` in the example.
- **Closed when**: the field edge of the example computes the `--bw-field` width.
- **The bench**: nothing.

### A step "carries a `$description`", and nothing asks for one

Kind: documentation

- **In Arena**: `skills/design/references/style-kernel.md`, section "What an answer may be", the
  paragraph beginning "What an answer may never be is a scale itself".
- **What it does**: "Both are dimensions and both carry a `$description`, because a step a plugin
  moves is a decision rather than a value." A plugin answering `fs-md` as
  `{ "$type": "dimension", "$value": { "value": 18, "unit": "px" } }` with no `$description` builds
  with exit 0, and `arena check`, `arena audit` and `arena usage` say nothing about it.
- **What it should do**: the sentence says whether the field is required.
  `contracts/design/StylePlugins.md` sets no such requirement for a step.
- **Reproduce**: write the `fs-md` entry above in a plugin, then run `arena build --src src --src
  design`, `arena check` and `arena audit`.
- **Benches**: Instagram, in a throwaway project; the halves answer no step.
- **Correction**: replace the sentence with "Both are dimensions. A `$description` beside a step is
  optional and records why the plugin moved it." The code correction refuses a step with no
  `$description`, at the cost of every plugin that moves a step without one.
- **Closed when**: the sentence says whether the field is required, and a probe of the other answer
  agrees with it.
- **The bench**: nothing.

### Bun's development server paints every placeholder at the full ink of its field

Kind: documentation

- **In Arena**: `skills/design/references/bundlers/bun-esbuild.md`, section "What differs from the
  other bundlers?"; the sheets that write `&::placeholder` with a nested `@supports`, which are
  `arena-input.css`, `arena-textarea.css`, `arena-combobox.css`, `arena-number-field.css` and
  `arena-command-palette.css`.
- **What it does**: the page says nothing about the development server. `Bun.serve` with
  `development: true`, which `bun --hot` runs, serves
  `.a { &::placeholder { color: red; @supports (color: color-mix(in lab, red, red)) { color: blue } } }`
  with the inner rule rewritten as `& { color: #00f }`, and Chromium drops it. The React Notion
  half shows its placeholder at `rgb(55, 53, 47)`, the full ink, where `bun build`, Vite and the
  Angular half paint the muted level.
- **What it should do**: the page of the bundler says which of its outputs reads a screen
  faithfully.
- **Reproduce**: serve the CSS above through `Bun.serve({ development: true, routes })` on Bun 1.4.0
  and read the computed colour of an input's placeholder in Chromium; it is red, and `bun build`
  output gives blue.
- **Benches**: Notion, React half under `bun run dev`; the Angular half and any `bun build` output
  paint the muted level.
- **Correction**: add to the list under "What differs from the other bundlers?" the bullet
  "`bun --hot` and `Bun.serve` with `development: true` rewrite the nested `@supports` of a
  `::placeholder` rule into a rule browsers drop, so a placeholder paints at the full ink of its
  field. A `bun build` output paints the muted level, so read a screen there." The code correction
  writes the `@supports` outside `&::placeholder`, at the cost of a larger sheet for every bundler.
- **Closed when**: the bullet is on the page, or the development server and `bun build` compute the
  same placeholder colour for `.arena-input__input`.
- **The bench**: nothing.

## Answered

Kept so the next reader does not raise them again. Each is a decision Arena has taken with its
reason, not an omission.

- **The colour of a card's eyebrow.** ClickUp and Duolingo both paint `card.eyebrow`, and both
  write the identical `color-mix(in oklab, var(--color-base-content) 62%, transparent)`. The count
  clears the bar and the decision is refused, because what the two rules change is how far the line
  is held back rather than which colour it takes, and a colour role names which colour and never
  how held back it is. `contracts/design/StylePlugins.md` carries the reasoning.
- **Nothing inside a chart's plot is reachable.** Grafana paints no part at all, and its screens are
  mostly plots. Every chart carries a manifest, so its frame, legend and tooltip each carry a part
  hook, and the plot does not: a mark's position is arithmetic that produces an SVG attribute, so
  the plot carries no slot and a product's data visualisation is the one region of its screen a
  plugin cannot re-skin. It still wears the skin, because every value a chart paints is a token the
  palette moves. `frameworks/CHARTS.md` carries the reasoning.
- **Instagram's LIVE marker.** It is an `ArenaBadge` with `tone="danger"`, `arena-mark-solid` and
  `arena-size-sm`, inside a wrapper that holds only its position. Against a hand-painted marker the
  size is 15px tall in both, the fill is `rgb(198, 35, 48)` and the label `rgb(255, 255, 255)` in
  both, and the offset from the foot of the ring is the same 8px. The two differ in the label face:
  the badge sets it in the skin's label face and a hand-painted marker inherits the system stack,
  which makes the badge 29.2px wide against 29.6px. The face is the skin's, so the difference is
  accepted.
- **An `ArenaIcon` carries no class of the project's own.** A bench that coloured one glyph apart
  from its neighbours, such as Instagram's pressed heart, wraps it in an element of its own and
  colours that, because the glyph takes the colour and size of the text around it. The contract on
  `ArenaIcon` says so, and a rule matching the sprite reference inside the svg would read markup
  the contract does not promise.
- **`unknown-input` reads Angular templates only.** Neither layer reports a binding to an output a
  component lacks, such as `(change)` or `onChange` on `ArenaTabs`. The rule is written for a static
  attribute on an `arena-` element in an Angular template, which is what its description in
  `scripts/generate/core/arena-cli/audit.ts` says; a React project reads a prop it lacks through its
  type check.
- **The sprite is served by a step the toolchain adds.** `arena.icons.generated.js` exports the
  sprite's file name, not a URL a bundler wrote, so every React half copies `icons-<hash>.svg` in its
  `build` and serves it from `Server.ts`, and every Angular half adds an `assets` entry. Importing
  the `.svg` as an asset is refused because Vite inlines a small one as a `data:` URL an
  `<svg><use>` does not load; each bundler family page under `skills/design/references/bundlers/`
  carries the step instead, Bun's beside the others.
