<script setup>
import Cabecera from './components/Cabezera.vue'
import Pie from './components/Pie.vue';

const alumnos = [];
</script>

<template>
  <Cabecera/>
  <router-view :alumnos="alumnos"/>
  <Pie/>
</template>
