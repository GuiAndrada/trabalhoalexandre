<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { collection, addDoc, onSnapshot, query, where } from 'firebase/firestore'
import { auth, db } from '../firebase/config'
import DetalheItem from '../components/DetalheItem.vue'

const descricao = ref('')
const valor     = ref('')
const despesas  = ref([])
const aviso     = ref('')
const itemSelecionado = ref(null)

let unsubscribe = null

const salvarDespesa = async () => {
  aviso.value = ''

  if (!descricao.value || !valor.value) {
    aviso.value = 'Preencha descricao e valor.'
    return
  }

  await addDoc(collection(db, 'financas'), {
    descricao: descricao.value,
    valor: Number(valor.value),
    userId: auth.currentUser.uid
  })

  descricao.value = ''
  valor.value = ''
}

const ouvirDespesas = () => {
  const q = query(
    collection(db, 'financas'),
    where('userId', '==', auth.currentUser.uid)
  )

  unsubscribe = onSnapshot(q, (snapshot) => {
    despesas.value = snapshot.docs.map((doc) => ({
      id: doc.id,
      ...doc.data()
    }))
  })
}

const selecionarItem = (item) => {
  itemSelecionado.value = item
}

const fecharDetalhe = () => {
  itemSelecionado.value = null
}

onMounted(() => {
  if (auth.currentUser) {
    ouvirDespesas()
  }
})

onBeforeUnmount(() => {
  if (unsubscribe) unsubscribe()
})
</script>

<template>
  <section class="card">

    <h1><i class="fa-solid fa-chart-line"></i> Dashboard</h1>
    <p class="muted">Somente usuarios logados podem acessar esta tela.</p>

    <div class="form-row">
      <input v-model="descricao" placeholder="Descricao (ex: Pizza)" />
      <input v-model="valor" type="number" step="0.01" placeholder="Valor" />
      <button @click="salvarDespesa">
        <i class="fa-solid fa-plus"></i> Salvar
      </button>
    </div>

    <p v-if="aviso" class="error">
      <i class="fa-solid fa-triangle-exclamation"></i> {{ aviso }}
    </p>

    <h3>Minhas despesas</h3>

    <ul v-if="despesas.length">
      <li
        v-for="item in despesas"
        :key="item.id"
        @click="selecionarItem(item)"
        style="cursor: pointer"
      >
        <strong>{{ item.descricao }}</strong> — R$ {{ item.valor }}
      </li>
    </ul>

    <p v-else class="muted">Ainda nao ha despesas cadastradas.</p>

  </section>

  <DetalheItem
    :item="itemSelecionado"
    @fechar="fecharDetalhe"
  />
</template>