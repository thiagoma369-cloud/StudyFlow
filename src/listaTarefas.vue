<script>
import './Styles/listaTarefas.css'
export default {
    props: {
        tarefas: {
            type: Array,
            required: true
        }
    },

    emits: ["alternar", "remover", "editar"],

    data() {
        return {
            editandoId: null,
            textoEditado: ""
        }
    },

    methods: {
        iniciarEdicao(tarefa) {
            this.editandoId = tarefa.id
            this.textoEditado = tarefa.titulo
        },

        salvarEdicao(id) {
            if (this.textoEditado.trim() !== "") {
                this.$emit("editar", {
                    id: id,
                    novoTitulo: this.textoEditado
                })
                //limpar o imput
                this.editandoId = null
                this.textoEditado = ""
            }
        }
    }
}
</script>

<template>
  <ul>
    <li v-for="tarefa in tarefas" :key="tarefa.id">

      <div v-if="editandoId === tarefa.id">
        <input v-model="textoEditado" type="text" />

        <button class="btn-save" @click="salvarEdicao(tarefa.id)">
          Salvar
        </button>
      </div>

      <div v-else>
        <span :style="{ textDecoration: tarefa.concluida ? 'line-through' : 'none' }">
          {{ tarefa.titulo }}
        </span>

        <button class="btn-success" @click="$emit('alternar', tarefa.id)">
          {{ tarefa.concluida ? "Desfazer" : "Concluir" }}
        </button>

        <button class="btn-secondary" @click="iniciarEdicao(tarefa)">
          Editar
        </button>

        <button class="btn-danger" @click="$emit('remover', tarefa.id)">
          Excluir
        </button>
      </div>

    </li>
  </ul>
</template>

<style>

</style>