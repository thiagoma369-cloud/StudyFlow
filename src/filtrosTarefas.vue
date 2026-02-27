<script>
import './styles/filtrosTarefas.css'
export default {
    props: {
        filtroAtual: {
            type: String,
            required: true
        }
    },

    emits: ["mudarFiltro"]
}
</script>

<template>
    <div class="filtros">
      <button 
     :class="{ativo: filtroAtual === 'todas'}"
      @click="$emit('mudarFiltro', 'todas')">
      Todas
    </button>
      
    <button 
    :class="{ativo: filtroAtual === 'pendentes'}"
    @click="$emit('mudarFiltro', 'pendentes')">
    Pendentes
    </button>
     
    <button
    :class="{ativo: filtroAtual === 'concluidas'}"
    @click="$emit('mudarFiltro', 'concluidas')">
    Concluídas
    </button>
    </div>
</template>

<style>
</style>