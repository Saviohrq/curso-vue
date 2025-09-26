<!--
    PROPS -> Propriedades
    A utilização de Props fornece uma comunicação entre componentes, podemos enviar informações estáticas, variáveis e funções
-->

<!--SCRIPT-->
<script setup>
    // Importar componente
    import Ex11Props2 from './Ex11-Props2.vue'

    // Variáveis
    let cidade = 'Teresina';
    let cidades = ['Teresina', 'Coelho Neto', 'Timon', 'Brejinho']

    // Função
    function mensagem(){
        alert('Função criado no componente Ex11-Props1');
    }
</script>
<!--HTML-->
<template>  
    <Ex11Props2 nome="Savio" idade="21" :cidade="cidade" :cidades="cidades" :funcao="mensagem"></Ex11Props2>    
</template>