<script setup lang="ts">
defineProps<{
  isRegister: boolean
}>()

const emit = defineEmits<{
  (e: 'toggle', value: boolean): void
}>()
</script>

<template>
  <div class="w-full max-w-[300px] flex justify-between mb-[30px]">

    <button
      @click="emit('toggle', false)"
      class="w-[48%] h-[36px] rounded-[6px] border-none cursor-pointer text-[12px] font-bold uppercase font-['Lato'] transition-colors"
      :class="!isRegister ? 'bg-white text-[#FF5F5F]' : 'bg-[#FF7A7A] text-white'"
    >
      LOGIN
    </button>

    <button
      @click="emit('toggle', true)"
      class="w-[48%] h-[36px] rounded-[6px] border-none cursor-pointer text-[12px] font-bold uppercase font-['Lato'] transition-colors"
      :class="isRegister ? 'bg-white text-[#FF5F5F]' : 'bg-[#FF7A7A] text-white'"
    >
      REGISTER
    </button>
  </div>
</template>
