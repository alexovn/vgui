<script setup lang="ts">
import type { ContextMenuRootEmits, ContextMenuRootProps } from 'reka-ui'
import type { UiMenuItem } from '../types/menu'
import {
  ContextMenuContent,
  ContextMenuPortal,
  ContextMenuRoot,
  ContextMenuTrigger,
  useForwardProps,
} from 'reka-ui'

import { computed } from 'vue'
import MenuItems from './MenuItems.vue'

const props = defineProps<ContextMenuRootProps & { items: UiMenuItem[], disabled?: boolean }>()
const emit = defineEmits<ContextMenuRootEmits & { select: [item: UiMenuItem] }>()
const rootProps = useForwardProps(
  computed(() => {
    const { items, disabled, ...root } = props
    return root
  }),
)
</script>

<template>
  <ContextMenuRoot
    v-bind="rootProps"
    @update:open="emit('update:open', $event)"
  >
    <ContextMenuTrigger
      as-child
      :disabled="disabled"
    >
      <slot name="trigger" />
    </ContextMenuTrigger>
    <ContextMenuPortal>
      <ContextMenuContent class="vgui-popup">
        <MenuItems
          kind="ContextMenu"
          :items="items"
          @select="emit('select', $event)"
        />
      </ContextMenuContent>
    </ContextMenuPortal>
  </ContextMenuRoot>
</template>
