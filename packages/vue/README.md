# @alexovn/vgui-vue

Vue 3 controls for the olive and slate VGUI themes. Import components by name from `@alexovn/vgui-vue` and load `@alexovn/vgui` in your app entry point. Reka UI primitives are internal to the wrappers.

## Installation

In a Vue 3.5.44 or later Vue 3 project, install both packages.

```sh
npm install @alexovn/vgui-vue @alexovn/vgui
```

## API

The table lists the main props and bindings. Each component exports a corresponding `Ui*Props` type for the full TypeScript API.

| Component | Props and bindings | Slots and events |
| --- | --- | --- |
| `UiButton` | `type` (`button` by default) and `disabled` for buttons, `to` and optional `target` for links, `square`, `asChild` | Default slot, native click |
| `UiLabel` | Optional `for` | Default slot |
| `UiFormField` | Required `label`, optional `group` | Default slot |
| `UiPanel` | Optional `title` | Default slot |
| `UiGroupBox` | Optional `legend` | Default slot |
| `UiSeparator` | `orientation` (`horizontal` by default), `decorative` (`true` by default) | — |
| `UiInput`, `UiTextarea` | String `v-model`, native attributes, `rows` on textarea | Native input and change |
| `UiCheckbox` | `v-model` (boolean by default, also supports `indeterminate`), `defaultValue`, `name`, `required`, `disabled` | — |
| `UiRadioGroup` | Required `options: UiOption[]`, `v-model`, `defaultValue`, `name`, `required`, `disabled` | `option({ option })` |
| `UiSelect` | Required `options: UiOption[]`, string `v-model`, `defaultValue`, `v-model:open`, `defaultOpen`, `placeholder`, `label`, `name`, `required`, `disabled` | `option({ option })`, `value({ value, option })` |
| `UiSlider` | Required `label`, `v-model` and `defaultValue` as `number[]`, `min`, `max`, `step`, `orientation`, `disabled`, optional `minCaption` and `maxCaption` | `valueCommit(number[])` |
| `UiDialog` | Required `title` and `description`, `v-model:open`, `defaultOpen`, `modal` | `trigger`, default, `footer` |
| `UiTabs` | Required `items: UiTab[]` and `label`, `v-model`, `defaultValue`, `orientation`, `activationMode` | `tab({ item })`, content slot named for the tab value or default `({ item })` |
| `UiScrollArea` | Native attributes. Set a height or width constraint to create overflow | Default slot |
| `UiTooltip` | Required `text`, optional `delayDuration` (350 ms by default) | Default trigger slot |
| `UiProgress` | Required `label`, `modelValue` (`null` for indeterminate), `max` (100 by default) | — |
| `UiDropdownMenu`, `UiContextMenu` | Required `items: UiMenuItem[]`, `disabled`, `modal`. Dropdown also supports `v-model:open` and `defaultOpen` | `trigger`, `select(item)` |
| `UiMenubar` | Required `items: UiMenu[]`, optional `label` | `select(item)` |
| `UiTable` | Required `columns: UiTableColumn[]`, `rows: UiTableRow[]`, and `caption`. Optional `rowKey` names the row's unique key field | `cell-<key>({ row, column, value })`, `empty` |
| `UiTree` | Required `nodes: UiTreeNode[]` and `label`. Select node objects with `v-model` and track expanded node IDs with `v-model:expanded` or `defaultExpanded` | `node({ node, expanded })` |

- `UiOption` and `UiTab` have string `label` and `value` fields and optional `disabled`.
- `UiMenuItem` has string `id` and `label` fields, with optional `disabled`, `shortcut`, `separator`, and nested `children`. Handle leaf actions in `@select`. Shortcut text is display-only. `UiMenu` groups items under an `id` and `label`.
- `UiTreeNode` has string `id` and `label` fields and optional `children`. `UiTableColumn` has string `key` and `label` fields. A `UiTableRow` is a `Record<string, unknown>`.

Use `UiFormField` with one labelable control. For composite controls, pass `group` and provide an accessible name on the control itself. Use a single focusable element in dialog, menu, and tooltip trigger slots.

`UiButton` renders an anchor when you pass `to`, which becomes the anchor's `href`. Use `as-child` with one child element or component to render that child with the button's styling and forwarded attributes.

On `UiTooltip`, attributes such as `id`, `class`, and `aria-label`, as well as listeners such as `@click`, apply to the element in the trigger slot.

## Theming

Set `data-vgui-theme="olive"` or `data-vgui-theme="slate"` on `<html>`. By default, dialogs, select popups, menus, and tooltips teleport to `body` and inherit the document theme through CSS. Put app-wide typography on `body` and shared theme token overrides on `<html>` so overlays inherit those styles too.

## Migrating from the previous API

- Remove `UiThemeProvider` and its import. Move its `theme` value to `data-vgui-theme` on `<html>`. For a theme switcher, update `document.documentElement.dataset.vguiTheme`. A theme attribute on an inner container still applies to controls inside that container. Its teleported overlays inherit the document theme.
- Change `UiButton` links from `<UiButton href="/settings">` to `<UiButton to="/settings">`.

## Examples

### Themed form fields

Set `data-vgui-theme="olive"` on `<html>` in your app's HTML entry point.

```vue
<script setup lang="ts">
import { UiFormField, UiInput, UiSelect } from '@alexovn/vgui-vue'
import { ref } from 'vue'
import '@alexovn/vgui'

const name = ref('')
const source = ref('internet')
const sources = [
  { label: 'Internet', value: 'internet' },
  { label: 'LAN', value: 'lan' },
]
</script>

<template>
  <UiFormField label="Player name">
    <UiInput
      v-model="name"
      name="player"
    />
  </UiFormField>
  <UiFormField
    label="Server source"
    group
  >
    <UiSelect
      v-model="source"
      :options="sources"
      label="Server source"
    />
  </UiFormField>
</template>
```

### Slider with endpoint captions

```vue
<script setup lang="ts">
import { UiSlider } from '@alexovn/vgui-vue'
</script>

<template>
  <UiSlider
    :default-value="[50]"
    :min="0"
    :max="100"
    label="Game volume"
    min-caption="Low"
    max-caption="High"
  />
</template>
```

### Dialog with a trigger

```vue
<script setup lang="ts">
import { UiButton, UiDialog } from '@alexovn/vgui-vue'
import { ref } from 'vue'

const open = ref(false)
</script>

<template>
  <UiDialog
    v-model:open="open"
    title="Connection details"
    description="Current server information."
  >
    <template #trigger>
      <UiButton>Connection details</UiButton>
    </template>

    <p>Connected over LAN.</p>

    <template #footer>
      <UiButton @click="open = false">
        OK
      </UiButton>
    </template>
  </UiDialog>
</template>
```
