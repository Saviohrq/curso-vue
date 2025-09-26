<!--SCRIPT-->
<script setup>

    // Função para validar formulário
    function validaForm(event){
        alert('Formulário validado!');

        event.preventDefault();
    }

</script>

<!--HTML-->
<template>
    <form action="http://www.youtube.com" @submit="validaForm">
        <input type="submit" value="Enviar o formulário">
    </form>
</template>