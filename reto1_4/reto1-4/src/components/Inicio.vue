<script setup>
import { ref } from 'vue';
import CardEvaluacion from './CardEvaluacion.vue';

const props = defineProps({
    alumnos: {
        type: Object,
        default: null
    }
})

const clasesPrueba = ['clase 1b', 'clase 2a', 'clase 3c'];
const umbrales = [70, 60, 50];
const evaluaciones = ref(Array.from({ length: 3 }));
const claseSeleccionada = ref('');


</script>
<template>
    <div class="root">
        <div class="contendorAlumno card text-bg-light mb-3">
            <h2 class="mb-3">Alumno</h2>

            <div class="mb-3">
                <label for="nombreAlumno" class="form-label">Nombre</label>
                <input type="text" class="form-control" id="nombreAlumno" placeholder="Nombre del alumno">
            </div>
            <select class="form-select mb-4" v-model="claseSeleccionada">
                <option disabled value="">Clase del alumno</option>
                <option v-for="(clase, c) in clasesPrueba" :value="clase" :key="c">{{ clase }}</option>
            </select>
            <button>Crear Alumno</button>
            <p>{{ evaluaciones }}</p>
        </div>
        <div class="contenedorCards">
            <CardEvaluacion :iE="e" :umbral="umbrales[e]" @sendEvaluacion="evaluaciones[e] = $event" v-for="(_, e) in evaluaciones" :key="e"/>
        </div>
    </div>

</template>

<style scoped>
.contenedorCards {
    display: flex;
    justify-content: center;
    gap: 2rem;           
    flex-wrap: wrap;     
}

.contendorAlumno {
    max-width: 69%;
    width: 69%;
    margin: auto;
    padding: 20px;

}


.root {
    max-width: 80%;
    height: 100%;
    margin: auto;
}

button {
    background-color: rgb(81, 81, 211);
    color: white;
    border-radius: 8px;
    border-color: rgb(81, 81, 211);

}
</style>