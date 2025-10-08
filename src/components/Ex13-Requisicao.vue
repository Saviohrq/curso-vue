<!--SCRIPT-->
<script setup>

// Importações
import { onMounted, ref } from 'vue';

// Vetor contendo as postangens (o vetor deve ser dinãmico)
let vetor = ref([]);

// OnMounted
onMounted(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
        .then(retorno => retorno.json())
        .then(retorno => vetor.value = retorno)
});
</script>

<!--HTML-->
<template>

    <h1>Requisições</h1>

    <table v-for="v in vetor">
        <tr>
            <td>{{ v.userId }}</td>
            <td>{{ v.id }}</td>
            <td>{{ v.title }}</td>
            <td>{{ v.body }}</td>
        </tr>
    </table>

</template>