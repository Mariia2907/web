<script setup lang="ts">
import { useRouter } from 'vue-router'
import OnboardingCard from '@/components/OnboardingCard.vue'
import matchImage from '@/assets/match.png'

const router = useRouter()

const handleNext = () => {
  router.push('/register')
}

const handleSkip = () => {
  router.push('/chat')
}
</script>

<template>
  <OnboardingCard
    :imageSrc="matchImage"
    title="FIND YOUR MATCH"
    description="Maecenas in placerat nibh. Integer sollicitudin sapien et massa varius venenatis. Nulla facilisis purus nec nibh posuere volutpat. Nunc congue, arcu sit amet imperdiet sodales, tellus odio sagittis turpis, sed tincidunt nibh urna in leo."
    :activeStep="3"
    @next="handleNext"
    @skip="handleSkip"
  />
</template>
