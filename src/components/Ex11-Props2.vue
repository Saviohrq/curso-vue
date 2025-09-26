<!--SCRIPT-->
<script setup>
    // Obter Props
    const props = defineProps(['nome', 'idade', 'cidade', 'cidades', 'funcao']);
</script>

<!--HTML-->
<template> 
    <h1>Nome: {{ nome }}</h1>
    <h1>Idade: {{ idade }}</h1>
    <p>Cidade: {{ cidade }}</p>

    <ul>
        <li v-for="c of cidades">{{ c }}</li>
    </ul>

    <button @click="funcao">Clique aqui</button>
</template>