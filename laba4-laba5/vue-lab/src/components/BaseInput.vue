<script setup lang="ts">
defineProps<{
  placeholder: string
  type?: string
  modelValue: string
  error?: boolean
}>()

defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :type="type || 'text'"
    :placeholder="placeholder"
    :value="modelValue"
    @input="$emit('update:modelValue', ($event.target as HTMLInputElement).value)"
    class="h-[48px] bg-white rounded-[6px] text-center text-[16px] font-['Lato'] text-[#333] outline-none w-full placeholder:text-gray-400 border-2"
    :class="error ? 'border-red-500' : 'border-transparent'"
  >
</template>
