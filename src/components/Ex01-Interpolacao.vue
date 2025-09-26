<!-- SCRIPT-->
<script setup>

  // Variáveis
  let nome = 'Sávio';
  let idade = 21;
  let num1 = 20;
  let num2 = 40;

</script>

<!-- HTML -->
<template>
  <p>{{ 'Olá ' + nome + ', você tem ' + idade + ' anos!' }}</p>
  <p>{{ num1+num2 }}</p>
</template>