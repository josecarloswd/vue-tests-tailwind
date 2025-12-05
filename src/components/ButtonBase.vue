<script setup lang="ts">
import { computed } from 'vue'
import { cva } from 'class-variance-authority' // , type VariantProps

const buttonVariants = cva('p-4', {
  variants: {
    variant: {
      primary: 'bg-blue-600 text-white hover:bg-blue-700',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
    },
  },
  defaultVariants: {
    variant: 'primary',
  },
})

// type Props = VariantProps<typeof buttonVariants>

// const props = defineProps<Props>()

type Variant = 'primary' | 'secondary'

const props = defineProps<{
  variant?: Variant
}>()

const classes = computed(() =>
  buttonVariants({
    variant: props.variant,
  }),
)
</script>

<template>
  <button :class="classes"><slot /></button>
</template>
