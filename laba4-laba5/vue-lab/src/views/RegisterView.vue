<script setup lang="ts">
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import iconImage from '@/assets/icon.png'
import BaseInput from '@/components/BaseInput.vue'
import AuthTabs from '@/components/AuthTabs.vue'

const router = useRouter()
const isRegister = ref(true)

const username = ref('')
const password = ref('')
const email = ref('')

const errors = reactive({
  username: '',
  password: '',
  email: ''
})

const validate = () => {
  let isValid = true

  errors.username = ''
  errors.password = ''
  errors.email = ''

  if (!username.value.trim()) {
    errors.username = 'User name is required'
    isValid = false
  }

  if (!password.value.trim()) {
    errors.password = 'Password is required'
    isValid = false
  } else if (password.value.length < 5) {
    errors.password = 'Password must be at least 5 chars'
    isValid = false
  }

  if (isRegister.value) {
    if (!email.value.trim()) {
      errors.email = 'Email is required'
      isValid = false
    } else {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      if (!emailRegex.test(email.value)) {
        errors.email = 'Invalid email format (e.g. name@mail.com)'
        isValid = false
      }
    }
  }

  return isValid
}

const handleSubmit = () => {
  if (validate()) {
    const formData = {
      mode: isRegister.value ? 'Registration' : 'Login',
      username: username.value,
      password: password.value,
      ...(isRegister.value && { email: email.value })
    }

    console.log('Form Submitted Successfully:', formData)
    router.push('/')
  } else {
    console.log('Validation Failed')
  }
}
</script>

<template>
  <div class="w-full min-h-screen bg-[#FF5F5F] font-['Lato'] flex flex-col items-center px-5 py-10 box-border">

    <div class="w-full flex justify-center items-end h-[120px] mt-[60px] mb-[20px]">
      <img :src="iconImage" alt="Fated logo" class="h-full w-auto object-contain">
    </div>

    <h1 class="font-['Cherry_Bomb_One'] text-[45px] text-white mb-[80px] tracking-[2px]">
      FATED
    </h1>

    <AuthTabs
      :isRegister="isRegister"
      @toggle="(val) => isRegister = val"
    />

    <div class="w-full max-w-[300px] flex flex-col gap-[14px] mb-[10px]">

      <div class="flex flex-col w-full">
        <BaseInput
          placeholder="user name"
          v-model="username"
          :error="errors.username.length > 0"
        />
        <span v-if="errors.username" class="text-white text-[10px] text-left mt-1 ml-1 font-bold">
          {{ errors.username }}
        </span>
      </div>

      <div class="flex flex-col w-full">
        <BaseInput
          type="text"
          placeholder="password"
          v-model="password"
          :error="errors.password.length > 0"
        />
        <span v-if="errors.password" class="text-white text-[10px] text-left mt-1 ml-1 font-bold">
          {{ errors.password }}
        </span>
      </div>

      <div v-if="isRegister" class="flex flex-col w-full">
        <BaseInput
          type="text"
          placeholder="email"
          v-model="email"
          :error="errors.email.length > 0"
        />
        <span v-if="errors.email" class="text-white text-[10px] text-left mt-1 ml-1 font-bold">
          {{ errors.email }}
        </span>
      </div>

    </div>

    <a href="#" class="text-[10px] text-white no-underline w-full max-w-[300px] text-right mt-[5px] mb-[40px] block font-['Lato'] hover:underline">
      FORGOT PASSWORD?
    </a>

    <button
      @click="handleSubmit"
      class="w-full max-w-[300px] h-[50px] bg-white text-[#FF5F5F] border-none rounded-[6px] text-[18px] font-[900] uppercase cursor-pointer mb-[35px] font-['Lato'] hover:bg-gray-100 transition-colors">
      {{ isRegister ? 'REGISTER' : 'LOGIN' }}
    </button>

    <p class="text-[12px] text-white text-center font-['Lato']">
      {{ isRegister ? 'ALREADY HAVE ACCOUNT?' : "DON'T HAVE ACCOUNT?" }}
      <a href="#" @click.prevent="isRegister = !isRegister" class="font-bold text-white no-underline ml-1">
        {{ isRegister ? 'LOGIN' : 'REGISTER' }}
      </a>
    </p>

  </div>
</template>
