<script>
import './styles/barraProgresso.css'
export default {
    props: {
        porcentagem: {
            type: Number,
            required: true
        }
    }
}
</script>

<template>
   <div class="barra-container">
       <div
          class="barra-progresso"
          :style="{width: porcentagem + '%'}"
          ></div>
    </div>
</template>

<style>

</style>