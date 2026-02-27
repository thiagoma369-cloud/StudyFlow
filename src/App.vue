<script>
import './styles/App.css'
import listaTarefas from './listaTarefas.vue'
import barraProgresso from './barraProgresso.vue'
import filtrosTarefas from './filtrosTarefas.vue'

export default {
  components: {
    listaTarefas,
    barraProgresso,
    filtrosTarefas
  },

  data() {
    return {
      novaTarefa: "",
      tarefas: [],
      proximoId: 1,
      filtroAtual: "todas"
    }
  },

  computed: {
    totalTarefas() {
      return this.tarefas.length
    },

    tarefasConcluidas() {
      return this.tarefas.filter(t => t.concluida).length
    },

    porcentagemProgresso() {
      if (this.totalTarefas === 0) return 0

      return Math.round(
        (this.tarefasConcluidas / this.totalTarefas) * 100
      )
    },

    tarefasFiltradas() {
      if (this.filtroAtual === "pendentes") {
        return this.tarefas.filter(t => !t.concluida)
      }

      if (this.filtroAtual === "concluidas") {
        return this.tarefas.filter(t => t.concluida)
      }

      return this.tarefas
    }
  },
  methods: {
    adicionarTarefa() {
      if (this.novaTarefa.trim() !== "") {

        this.tarefas.push({
          id: this.proximoId,
          titulo: this.novaTarefa,
          concluida: false
        })

        this.proximoId++
        this.novaTarefa = ""
      }
    },

    alternarConclusao(id) {
      const tarefa = this.tarefas.find(t => t.id === id)

      if (tarefa) {
        tarefa.concluida = !tarefa.concluida
      }
    },

    removerTarefa(id) {
      this.tarefas = this.tarefas.filter(t => t.id !== id)
    },

    mudarFiltro(novoFiltro) {
      this.filtroAtual = novoFiltro
    },

    salvarNoLocalStorage() {
      localStorage.setItem(//salvar item
        "tarefas",
        JSON.stringify(this.tarefas)//trasforma array/obj em string
      )
    },

    editarTarefa(dados) {
      const tarefa = this.tarefas.find(t => t.id === dados.id)

      if (tarefa) {
        tarefa.titulo = dados.novoTitulo
      }
    }
  },

  watch: {//observar
    tarefas: {
      deep: true,//serve pra identificar mudanças profundas
      handler() {//manipular
        this.salvarNoLocalStorage()
      }
    }
  },

  mounted() {
    const tarefasSalvas = localStorage.getItem("tarefas")

    if (tarefasSalvas) {
      this.tarefas = JSON.parse(tarefasSalvas)

      const maiorId = this.tarefas.reduce(
        (max, t) => t.id > max ? t.id : max,
        0
      )

      this.proximoId = maiorId + 1
    }
  }
}
</script>

<template>
  <div class="container">
    <h1>StudyFlow</h1>

    <input v-model="novaTarefa" type="text" placeholder="Digite uma tarefa" @keyup.enter="adicionarTarefa" />

    <button class="btn-primary" @click="adicionarTarefa">
      Adicionar
    </button>

    <p>
      Total: {{ totalTarefas }} |
      Concluídas: {{ tarefasConcluidas }} |
      Progresso: {{ porcentagemProgresso }}%
    </p>


    <filtrosTarefas :filtroAtual="filtroAtual"
     @mudarFiltro="mudarFiltro" />

    <listaTarefas :tarefas="tarefasFiltradas"
     @alternar="alternarConclusao" 
     @remover="removerTarefa"
     @editar="editarTarefa" />

    <barraProgresso :porcentagem="porcentagemProgresso" />
  </div>

</template>

<style></style>

 
