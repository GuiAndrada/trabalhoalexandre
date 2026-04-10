<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/authStore'

const router = useRouter()
const authStore = useAuthStore()

const fazerLogout = async () => {
  await authStore.logout()
  router.push('/login')
}
</script>

<template>
  <section class="card">

    <h1><i class="fa-solid fa-user"></i> Perfil</h1>
    <p class="muted">Informacoes da sua conta.</p>

    <div class="form-row">
      <p>
        <i class="fa-solid fa-envelope"></i>
        <strong> E-mail: </strong> {{ authStore.user?.email }}
      </p>
    </div>

    <button @click="fazerLogout">
      <i class="fa-solid fa-right-from-bracket"></i> Sair da conta
    </button>

  </section>
</template>