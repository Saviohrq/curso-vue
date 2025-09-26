<!--SCRIP-->
<script setup>

    // Funcão
    function message(){
        alert('Executando a função!')
    }

</script>

<!--HTML-->
<template>
    <input type="text" @keyup.enter="message">
</template>