<script setup>
import { ref } from 'vue'
import { supabase } from '../lib/supabase'
import { Lock, Mail, LogIn } from 'lucide-vue-next'

const email = ref('')
const password = ref('')
const loading = ref(false)
const errorMsg = ref('')

const handleLogin = async () => {
  loading.value = true
  errorMsg.value = ''

  const { error } = await supabase.auth.signInWithPassword({
    email: email.value.trim(),
    password: password.value
  })

  if (error) {
    errorMsg.value = 'Email atau password salah!'
  }
  loading.value = false
}
</script>

<template>
  <div class="min-h-screen bg-slate-100 flex items-center justify-center p-4">
    <div class="bg-white p-8 rounded-2xl shadow-md border border-slate-200 max-w-sm w-full">
      <div class="text-center mb-6">
        <span class="bg-emerald-600 text-white font-extrabold px-3 py-1.5 rounded-xl text-base inline-block mb-3">
          35K
        </span>
        <h1 class="text-xl font-bold text-slate-800">Login Sistem POS</h1>
        <p class="text-xs text-slate-500 mt-1">Masuk sebagai Admin atau Kasir Toko</p>
      </div>

      <div v-if="errorMsg" class="mb-4 p-3 bg-red-50 border border-red-200 text-red-600 text-xs font-medium rounded-lg text-center">
        {{ errorMsg }}
      </div>

      <form @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Email Akun</label>
          <div class="relative">
            <Mail class="w-4 h-4 absolute left-3 top-2.5 text-slate-400" />
            <input
              v-model="email"
              type="email"
              required
              placeholder="kasir@toko35k.com"
              class="w-full pl-9 pr-3 py-2 border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Password</label>
          <div class="relative">
            <Lock class="w-4 h-4 absolute left-3 top-2.5 text-slate-400" />
            <input
              v-model="password"
              type="password"
              required
              placeholder="••••••••"
              class="w-full pl-9 pr-3 py-2 border border-slate-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
            />
          </div>
        </div>

        <button
          type="submit"
          :disabled="loading"
          class="w-full py-2.5 bg-emerald-600 hover:bg-emerald-700 disabled:bg-slate-300 text-white font-bold rounded-xl text-sm flex items-center justify-center gap-2 transition cursor-pointer"
        >
          <LogIn class="w-4 h-4" />
          {{ loading ? 'Memeriksa...' : 'Masuk ke Aplikasi' }}
        </button>
      </form>
    </div>
  </div>
</template>
