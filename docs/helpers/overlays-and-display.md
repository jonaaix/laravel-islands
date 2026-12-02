# Overlays & Display

Overlays are teleported to `<body>`, so no scrolling ancestor or `overflow-hidden` card
clips them, and they share one [stacking order](/styling#stacking-order). They are
controlled: they take `:open` and emit `close`, never closing themselves — which is what
lets a callsite refuse to close a dirty form.

## `Modal`

```vue
<Modal :open="editing" :title="t('Edit photo')" size="lg" :close-label="t('Close')" @close="editing = false">
    <p>…</p>
    <template #footer>
        <Button tone="secondary" @click="editing = false">{{ t('Cancel') }}</Button>
        <Button tone="cta" @click="save">{{ t('Save') }}</Button>
    </template>
</Modal>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `open` | `false` | Renders nothing while false. |
| `title` | `''` | Header text; without one the close button floats over the content. |
| `size` | `'md'` | `sm` · `md` · `lg` for content-height windows, `xl` · `full` for ones that fill the screen. |
| `align` | `'auto'` | `auto` follows the panel's live height: taller than half the window it is centred, shorter it sits near the top and grows downwards instead of jumping while its content loads. `center` and `top` force either. `FormModal` uses the same default. |
| `closable` | `true` | `false` drops the close button and ignores backdrop and Escape. |
| `closeOnBackdrop`, `closeOnEscape` | `true` | Emit `close`. |
| `closeLabel` | `'Close'` | Accessible label of the close button. |

Event: `close`. Slots: default, `#title`, `#actions` (beside the close button), `#footer`.
Focus stays inside while open and returns to the opener on close; the page behind does not scroll
while any modal is open.

## `FormModal`

`Modal` for a form: the fields sit in a `<form>`, Cancel and the primary action share the
footer.

```vue
<FormModal :open="creating" :title="t('New user')" :cancel-label="t('Cancel')" :submit-label="t('Create user')" :submit-disabled="!valid" :busy="saving" @cancel="creating = false" @submit="create">
    <TextField v-model="form.name" required />
</FormModal>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `open`, `title`, `size` | as `Modal` | |
| `closeOnBackdrop` | `false` | A stray click must not drop typed values. |
| `closeOnEscape` | `true` | |
| `cancelLabel`, `submitLabel` | `'Cancel'`, `'Save'` | |
| `submitTone` | `'cta'` | `cta` or `danger`. |
| `submitDisabled` | `false` | Greys the primary button while the form is invalid. |
| `busy` | `false` | Disables both buttons, spinner on the primary one. |

Events: `cancel`, `submit`. Slots: default, `#title`, `#footer` (replaces the buttons,
keeps the chrome).

## Confirm

Mount `ConfirmHost` once in the island root with `provideConfirm()`, then ask from
anywhere below:

```js
const confirm = useConfirm();

const yes = await confirm({
    title: t('Delete this photo?'),
    message: t('This cannot be undone.'),
    confirmLabel: t('Delete'),
    cancelLabel: t('Cancel'),
    tone: 'danger',
});
```

Cancel, Escape, a click beside the window, a missing host and a second question while
the first is open all resolve `false`.

## Toasts

Mount `ToastHost` once with `provideToasts()`, then:

```js
const toast = useToast();

toast.success(t('Saved.'));
toast.warning(t(':name cannot be deleted.', { name }), t('Delete refused'));
toast({ tone: 'danger', title: t('Upload failed'), message: error.message, duration: 0 });
```

| Method | Duration | |
| --- | --- | --- |
| `toast.info`, `.success` | 5s | `(message, title?)` |
| `toast.warning` | 8s | |
| `toast.danger` | 10s | |
| `toast(request)` | as given | `{ tone, title, message, duration }`; `0` stays until closed. Returns the id. |
| `toast.dismiss(id)`, `toast.clear()` | | |

`provideToasts()` must live in the component that renders `ToastHost`. A result that has
a place in the view is better shown there than as a toast.

## `Sheet`

A panel that rises from the bottom edge on a phone — a menu, a form or a whole screen — or slides in from the right on
a wide screen. Dragging a bottom sheet down, tapping the
overlay or pressing Escape emits `close`. It joins the modal stack, so a sheet over a modal lands above it.

```vue
<Sheet :open="open" :title="t('Model')" :close-label="t('Close')" @close="open = false">
    <ModelList />
    <template #footer><Button :label="t('Done')" @click="open = false" /></template>
</Sheet>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `open` | `false` | Shown while true. |
| `side`, `panelClass` | `'bottom'`, `'w-full max-w-md'` | `right` slides in from the right edge at full height, `panelClass` sets its width; it has no handle and does not drag. |
| `title`, `description` | `''` | The header; also the `#title` slot. `#actions` sits beside it. |
| `full` | `false` | Takes the full height below the status bar. |
| `divided` | `false` | Lines under the header and above the footer. |
| `handleOnly` | `false` | Only handle and header start a drag; otherwise a body that does not scroll drags too. |
| `closeLabel` | `''` | Set, a close button ends the header. |
| `bodyClass` | `'px-4 pt-3'` | Padding of the content; the bottom safe area is always added. |

The panel's colour comes from the theme: `mergeTheme(theme, { sheet: { surface: 'bg-… ring-…' } })`.

## `Popover`

The anchored panel behind menus, comboboxes and inline editors. Repositions on scroll and
resize, flips at the viewport edge.

| Prop | Default | Purpose |
| --- | --- | --- |
| `anchor` | `null` | A ref or element to position against. |
| `open` | `false` | |
| `width` | `260` | Pixels; `null` leaves sizing to classes. |
| `offset`, `margin` | `4`, `16` | Gap to the anchor; minimum distance to the viewport edge. |
| `side` | `'bottom'` | `top`, `bottom`, `left` or `right` of the anchor. |
| `align` | `null` | `start`, `end` or `center` along that side. Unset, a panel under its anchor grows from the third of the window the anchor sits in. |
| `flip` | `true` | Moves to the opposite side when the chosen one has no room. |
| `backdrop` | `true` | The layer that closes the panel on a click beside it. |
| `zIndex` | `60` | |

Event: `close` on a click outside or Escape. Exposes `position()`.

## `HoverCard`

A panel that opens while the pointer rests on its trigger — a preview, never an action. It waits before opening
and closing, so passing over the trigger does not flash it; moving into the panel keeps it open. Touch has no
hover, so it never opens there.

```vue
<HoverCard v-model:open="previewOpen" side="right" :open-delay="300">
    <Avatar :src="person.photo" />
    <template #content><PersonSummary :person="person" /></template>
</HoverCard>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `open` | `false` | Bound with `v-model:open`. |
| `openDelay`, `closeDelay` | `300`, `150` | Milliseconds; a card already open moves to the next trigger at once. |
| `side`, `align`, `offset`, `width` | `'right'`, `null`, `8`, `288` | As for `Popover`. |
| `disabled` | `false` | Opens nothing, and closes an open card. |

## `Progress`

A filled bar for how far something has come; the tone carries the verdict.

```vue
<Progress :value="72" tone="warning" size="xs" :aria-label="t('Weekly usage')" />
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `value`, `max` | `0`, `100` | The fill is `value / max`, clamped. |
| `tone` | `'primary'` | `primary` · `neutral` · `success` · `warning` · `danger` |
| `size` | `'sm'` | `xs` (2 px, the active tab line) · `sm` (4 px) · `md` (6 px) |
| `ariaLabel` | `''` | What the bar measures. |

## `Kbd`

One key of a shortcut. Pass the label the platform shows (`⌘`, `Ctrl`); a combination is several `Kbd` side by side.

```vue
<Kbd value="⌘" /><Kbd value="K" />
```

## `Separator`

A hairline between groups. `orientation` is `horizontal` (default) or `vertical`; set `:decorative="false"` when a
screen reader should announce the split.

## `Avatar`

A round face for a person or an agent; without a picture, or when it fails to load, the initials of `name` keep the
shape. `size` is `2xs` (20 px) · `xs` · `sm` · `md` (32 px, default) · `lg`.

```vue
<Avatar :src="agent.avatarUrl" :name="agent.name" size="xs" />
```

## `Collapsible`

A quiet line that folds its details open beneath it — a step in a log, a tool call, fine print. The details are
built on first opening, so a long list of closed lines stays cheap. Without details the line does not open.

```vue
<Collapsible v-model:open="open" :label="step.label" :icon="running ? 'arrow-path' : step.icon" :spinning="running" :tone="step.failed ? 'danger' : 'neutral'">
    <StepDetails :step="step" />
</Collapsible>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `open` | `false` | Bound with `v-model:open`. |
| `label` | — | The line's text, truncated. |
| `icon`, `spinning`, `tone` | `null`, `false`, `'neutral'` | Leading icon (also `#icon`), turning while a step runs, red for `danger`. |

## `ShimmerText`

Text a soft shine runs across while something is in progress. The shine moves by transforms only, so it does not
repaint the text; with reduced motion the text stays still.

```vue
<ShimmerText :text="t('Thinking …')" class="font-medium" />
```

## `Menu` and `MenuItem`

A dropdown of actions. Beyond three actions in a row, this replaces them.

```vue
<Menu :width="220">
    <template #trigger="{ toggle, open }">
        <Button tone="secondary" @click="toggle">{{ t('More') }}</Button>
    </template>
    <MenuItem @click="inbound()">{{ t('Inbound') }}</MenuItem>
    <MenuItem :href="searchUrl">{{ t('Search the web') }}</MenuItem>
    <MenuItem tone="danger" @click="remove()">{{ t('Delete') }}</MenuItem>
</Menu>
```

The menu follows the WAI-ARIA menu button pattern. It marks the first focusable element in
`#trigger` with `aria-haspopup`, `aria-expanded` and `aria-controls`. Enter, Space and ↓ on
the trigger open it on the first item (or the checked one), ↑ on the last. Inside, ↑ ↓ Home
End move, a typed letter jumps to the item it starts, Enter and Space activate, Escape closes
and hands focus back to the trigger, Tab closes and moves on. Activating an item closes the
menu; the default slot still receives `close` for anything else.

| `Menu` prop | Default | Purpose |
| --- | --- | --- |
| `width` | `200` | Pixels, `'trigger'` to match the trigger and follow it, or `'content'` to grow with the longest entry, up to the window. |
| `minWidth` | `null` | The floor for `width="trigger"` and `width="content"`. |
| `maxHeight` | `null` | Scrolls the list beyond this height; the checked item is in view on open. |
| `side`, `align`, `offset` | `'bottom'`, `null`, `4` | As for `Popover`; the menu flips when its side has no room. |
| `trigger` | `'click'` | `context` makes `#trigger` an area that opens the menu at the pointer on right-click and long-press. |
| `label` | `''` | Names the menu for screen readers where no trigger does — a context menu. |
| `zIndex` | `60` | |
| `open` | `null` | Bound with `v-model:open`: opens and closes the menu from outside and reports each change. A context menu only closes this way. |
| `disabled` | `false` | The trigger opens nothing; a context area leaves the browser's own menu alone (e.g. on touch). |

Exposes `openAt(event)` — one menu shared by many rows opens beside the row that was
right-clicked — and `close()`.

| `MenuItem` prop | Default | Purpose |
| --- | --- | --- |
| `href`, `target` | `''`, `'_blank'` | A link. `target="_self"` keeps it in the tab; a `click` handler may call `preventDefault()` and hand it to a router. |
| `tone` | theme | `default` · `danger`. |
| `disabled` | `false` | |
| `description` | `''` | A second line under the label. |
| `checked` | `null` | Set, the item is a choice: `menuitemradio`, or `menuitemcheckbox` with `multiple`. A check mark trails it. |
| `multiple` | `false` | A checkbox item; it keeps the menu open. |
| `keepOpen` | `false` | Activating the item leaves the menu open. |

Slots: default (the label), `#leading` (any content, `#icon` still works), `#description`,
`#trailing` (a shortcut, a count; replaces the check mark).

`MenuGroup` gathers items under a `label` (or `#label`), `MenuSeparator` draws the line
between groups. `MenuSub` opens a nested menu beside its item on hover, →, Enter or Space;
← and Escape close it again. It takes `label`, `description`, `disabled`, `width` (`200`),
`maxHeight` and `value` — the current choice inside, shown beside the label ("Effort · High") — and the items as its
default slot.

```vue
<Menu :width="240" :max-height="320">
    <template #trigger="{ toggle }"><IconButton :label="t('Speed')" @click="toggle">…</IconButton></template>
    <MenuGroup :label="t('Speed')">
        <MenuItem v-for="s in speeds" :key="s" :checked="speed === s" @click="speed = s">{{ s }}×</MenuItem>
    </MenuGroup>
    <MenuSeparator />
    <MenuSub :label="t('Move to')">
        <MenuItem v-for="p in projects" :key="p.id" @click="move(p.id)">{{ p.name }}</MenuItem>
    </MenuSub>
</Menu>

<Menu trigger="context" :label="t('Project')">
    <template #trigger><ProjectRow :project="project" /></template>
    <MenuItem @click="rename()">{{ t('Rename') }}</MenuItem>
</Menu>
```

## `Tooltip`

```vue
<Tooltip :text="t('Paid')"><Icon name="m-check-circle" class="h-4 w-4" /></Tooltip>
```

Props: `text` (empty renders nothing), `placement` (`top` · `bottom` · `left` · `right`),
`delay` (`80`). Positioned with fixed coordinates, so a trigger inside a scrolling table
is not clipped. `IconButton` and `EditButton` wrap themselves in one. A `class` or other
attribute lands on the trigger, so `class="shrink-0"` sizes it inside a flex row.

Hover opens it after the delay; focus only when it comes from the keyboard, so a dialog
that focuses its first button does not show a tip. A press on the trigger and Escape close
it, as does a trigger that leaves the page, moves from under the pointer or loses its text.

The tip renders into `body`. A component that lives elsewhere — inside a shadow root, say —
hands its descendants another target with `provideTeleportTarget(element)`; a ref works too,
read when the tip first shows.

## `Alert`

A message inside the view, beside what it talks about — never a toast. Built after shadcn's alert: a hairline frame,
the icon on a round halo in a narrow first column, a medium title naming the state and a muted sentence for what
follows. The tone
tints frame, fill, halo and icon: amber warns, emerald confirms, red is wrong, neutral carries plain information.

```vue
<Alert tone="warning" icon="o-exclamation-triangle" :title="t('Folder not found')" :description="folder" />
<Alert icon="o-arrow-path" :title="t('Update available')">
    <template #actions><Button tone="primary" size="sm" @click="reload">{{ t('Reload') }}</Button></template>
</Alert>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `tone` | theme (`neutral`) | `neutral` · `info` · `success` · `warning` · `danger`. |
| `icon` | `null` | From your icon set; also the `#icon` slot. |
| `title`, `description` | `''` | Also the `#title` and default slots. |
| `closeLabel` | `''` | Set, a close button ends the alert and emits `close`. |

Slots: `#actions` under the text. Warnings and dangers carry `role="alert"`, the rest `role="status"`.

## `Badge`

```vue
<Badge tone="emerald">{{ t('Paid') }}</Badge>
<Badge tone="amber" icon="m-clock">{{ t('Await payment') }}</Badge>
```

Props: `tone` (`gray` · `emerald` · `amber` · `red` · `blue` · `violet` · `primary`),
`icon` (a name from your set), `numeric` (tabular figures for a count).

## `Skeleton`

The shape of content that has not arrived. It reserves the room, so nothing jumps when the
data lands — a loading view is the finished view drawn in grey, never a spinner on an empty page.

```vue
<Skeleton :height="36" class="mb-3" />
<Skeleton variant="text" :lines="3" width="24rem" />
<Skeleton variant="circle" :width="40" />
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `variant` | `'block'` | `block` · `text` · `circle`. |
| `width`, `height` | `'100%'`, `'1rem'` | CSS lengths; a number is pixels. A circle takes `width` for both. |
| `lines` | `3` | Rows of a `text` skeleton; the last one stops short like a paragraph. |
| `rounded` | `'rounded-md'` | The rounding of a block. |

## `PersonChip`

An avatar with the name beside it; without a picture the initial keeps the shape.
Props: `name` (required), `image`, `avatar` (default `true`; `false` drops the picture and the
initial, for a chip that stands beside a larger avatar of the same person).

## `Tabs`

```vue
<Tabs v-model="state.tab" :items="[
    { key: 'active', label: t('Active'), icon: 'o-bolt', count: counts.active },
    { key: 'all', label: t('All orders'), icon: 'o-archive-box', count: counts.all },
]" />
```

Props: `items` (`{ key, label, icon?, count?, disabled?, mark?: { icon, text? } }[]`),
`modelValue`, `iconOnly` (`false`). Slot `#end` places content at the strip's right edge.

Slot `#count="{ item, active }"` fills a tab's badge with your own markup instead of the
plain `count`. The badge still shows only on tabs that have a `count`, so other tabs fall
back to the number:

```vue
<Tabs v-model="state.tab" :items="items">
    <template #count="{ item }">
        {{ item.count }}<template v-if="item.key === 'changes'"> ·
            <span class="text-emerald-600 dark:text-emerald-400">+{{ totals.added }}</span>
            <span class="text-red-600 dark:text-red-400">−{{ totals.removed }}</span>
        </template>
    </template>
</Tabs>
```

`iconOnly` is for a strip without room for its words: a tab with an icon shows only the
icon and its count or mark, and keeps its label as accessible name and tooltip. While the
pointer rests on a mark, only the mark's tooltip shows. A tab without an icon keeps its label.

## `Card` and `CardMedia`

```vue
<Card :href="productUrl" :active="selected">
    <template #media><CardMedia ratio="3 / 2"><img :src="row.image" alt=""></CardMedia></template>
    <h3>{{ row.name }}</h3>
    <template #footer><Badge>{{ row.sku }}</Badge></template>
</Card>
```

`Card` takes `href` (renders an `<a>`), `active`, `interactive` (`true`); slots `#media`,
`#header`, default, `#footer`. `CardMedia` takes `ratio`, falling back to the theme's
`card.mediaRatio` (see [Theming](/theming)); `provideCardDefaults({ mediaRatio })` still works.

## `List` and `ListItem`

A hairline-divided list of label-and-description rows. `ListItem` takes `label`,
`description`, `descriptionTone` (`'muted'`); the default slot renders trailing content.

## `Table`

A thin frame around a native `<table>`: `w-full text-sm`, uniform `<th>` and `<td>`
padding and the uppercase header caption, applied through `:where()` so any utility class
on a cell wins. Truncation is deliberately not applied — let the region scroll instead.

```vue
<Table>
    <thead><tr><th>{{ t('Order') }}</th><th class="text-right">{{ t('Amount') }}</th></tr></thead>
    <tbody><tr v-for="row in rows" :key="row.id"><td>{{ row.number }}</td><td class="text-right tabular-nums">{{ row.total }}</td></tr></tbody>
</Table>
```

| Prop | Default | Purpose |
| --- | --- | --- |
| `dividers` | `false` | A 1px line between rows and under the header, none after the last row. |
| `stickyHeader` | `false` | The header cells stay at the top of the nearest scroll container, on an opaque background in light and dark. |
| `keepLineBreaks` | `false` | Cells keep the line breaks of their text and align to the top. |

Header cells align with `text-start`, so a right-to-left page aligns them to the right.

For a table with search, filters, sorting and pagination, see
[Laravel Islands Datagrid](https://jonaaix.github.io/laravel-islands-datagrid/).

## `SwipeRow` and `SwipeSlide`

A row a thumb moves through: one slide per view, snapping into place, a dot per slide
underneath, no scrollbar. Below `sm` by default — a pointer scrolls a wide row perfectly
well — and at every width with `always`. The slides bring no look of their own, so the same
row carries stat cards, a photo strip or a set of filter chips.

```vue
<SwipeRow :track-class="'sm:flex-wrap sm:rounded-xl sm:bg-white sm:px-4 sm:py-2 sm:ring-1 sm:ring-gray-200'">
    <SwipeSlide v-for="card in cards" :key="card.key" class="rounded-xl bg-white p-4 ring-1 ring-gray-200">
        …
    </SwipeSlide>
</SwipeRow>
```

| Prop | Default | Meaning |
| --- | --- | --- |
| `always` | `false` | A row at every width instead of below `sm` only. The breakpoint itself is fixed: a Tailwind variant assembled at runtime never reaches the compiled stylesheet. |
| `dots` | `true` | The indicator under the row. It is an indicator, not a control — the thumb is what moves the row, so the dots carry no wording and no focus. |
| `trackClass` | `''` | Classes for the rail itself: the frame it wears above the breakpoint, its own padding. The component's own class goes to the block around rail and dots. |

The rail keeps two pixels of padding, because a `ring` is drawn outside the element and a
slide as wide as the rail would have its outline clipped at both edges. `active` and `slides`
are exposed on the component for a caller that wants to show the position elsewhere.
