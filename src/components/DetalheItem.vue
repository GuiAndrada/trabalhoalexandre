<script setup>
const props = defineProps({
  item: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['fechar'])

const fechar = () => {
  emit('fechar')
}
</script>

<template>
  <div v-if="item" class="modal-overlay" @click.self="fechar">

    <section class="card modal-card">

      <h2><i class="fa-solid fa-receipt"></i> Detalhe do Item</h2>

      <p>
        <i class="fa-solid fa-tag"></i>
        <strong> Descricao: </strong> {{ item.descricao }}
      </p>

      <p>
        <i class="fa-solid fa-money-bill-wave"></i>
        <strong> Valor: </strong> R$ {{ item.valor }}
      </p>

      <button @click="fechar">
        <i class="fa-solid fa-xmark"></i> Fechar
      </button>

    </section>

  </div>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
}

.modal-card {
  min-width: 300px;
}
</style>