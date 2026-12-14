<script setup lang="ts">
import {
  TooltipContent,
  TooltipPortal,
  TooltipProvider,
  TooltipRoot,
  TooltipTrigger,
} from 'reka-ui'

defineOptions({
  inheritAttrs: false,
})

defineProps<{ text: string, delayDuration?: number }>()
</script>

<template>
  <TooltipProvider :delay-duration="delayDuration ?? 350">
    <TooltipRoot>
      <TooltipTrigger
        v-bind="$attrs"
        as-child
      >
        <slot />
      </TooltipTrigger>

      <TooltipPortal>
        <TooltipContent
          class="vgui-tooltip"
          :side-offset="5"
        >
          {{ text }}
        </TooltipContent>
      </TooltipPortal>
    </TooltipRoot>
  </TooltipProvider>
</template>
