<script setup lang="ts">
import type { PrimitiveProps } from 'reka-ui'
import { Primitive } from 'reka-ui'
import { computed } from 'vue'

type UiButtonProps = {
  asChild?: PrimitiveProps['asChild']
  square?: boolean
} & (
  | {
    to?: never
    target?: never
    type?: 'button' | 'submit' | 'reset'
    disabled?: boolean
  }
  | {
    to: string
    target?: string
    type?: never
    disabled?: never
  }
)

const props = defineProps<UiButtonProps>() as Readonly<UiButtonProps>

const computedProps = computed(() => {
  if (props.to !== undefined) {
    return {
      as: 'a',
      asChild: props.asChild,
      square: props.square,
      href: props.to,
      target: props.target,
    }
  }

  return {
    as: 'button',
    asChild: props.asChild,
    square: props.square,
    type: props.type ?? 'button',
    disabled: props.disabled,
  }
})
</script>

<template>
  <Primitive
    class="vgui-button"
    :class="{ 'vgui-button--square': square }"
    v-bind="computedProps"
  >
    <slot />
  </Primitive>
</template>
