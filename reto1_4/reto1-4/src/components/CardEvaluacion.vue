<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
    iE: {
        type: Number,
        default: null
    },
    umbral: {
        type: Number,
        default: null
    }
});
const emit = defineEmits(['sendEvaluacion']);


const evaluacion = ref({ "examenes": Array(3).fill(null), "recuperacion": null });

function comprobarExamen(iEx) {
    const nota = evaluacion.value.examenes[iEx];
    if (nota === null || nota === '') return '';
    return nota >= props.umbral ? 'aprobado' : 'suspenso';
}

function examenesCompletos() {
    return evaluacion.value.examenes.every(e => e !== null && e !== '');
}

function examenesAprobados() {
    return evaluacion.value.examenes.every((_, iEx) => comprobarExamen(iEx) === 'aprobado');
}

function necesitaRecuperacion() {
    return examenesCompletos() && !examenesAprobados();
}

function comprobarEvaluacion() {
    if (!examenesCompletos()) return '';
    if (examenesAprobados()) return 'aprobado';
    return evaluacion.value.recuperacion >= 50 ? 'aprobado' : 'suspenso';
}

watch(evaluacion,
    (eAux) => {
        emit('sendEvaluacion', {
            examenes: [...eAux.examenes],
            recuperacion: eAux.recuperacion,
            estado: comprobarEvaluacion()
        });
    },
    { deep: true });

</script>
<template>
    <div class="cardEvaluacion card text-bg-light mb-3">
        <div class="contenedorTituloEvaluacion">
            <h3 :class="`${comprobarEvaluacion()}Color`">{{ props.iE + 1 }}ª Evaluacion</h3>
        </div>
        <!--input examenes-->
        <div :class="`form-floating mb-3 `" v-for="(_, ex) in evaluacion.examenes" :key="ex">
            <input type="number" :class="`form-control ${comprobarExamen(ex)}`" v-model.number="evaluacion.examenes[ex]"
                :placeholder="`Examen ${ex + 1}`" min="0" max="100" :id="`ex${ex}_${props.iE}`">

            <label :for="`ex${ex}_${props.iE}`">Examen {{ ex + 1 }}</label>
        </div>
        <!--input recuperacion-->
        <div class="form-floating mb-4" v-if="necesitaRecuperacion()">
            <input type="number" name="recuperacion" class="form-control" v-model.number="evaluacion.recuperacion"
                placeholder="Recuperacion" min="0" max="10" default-value="0" :id="`recuperacion_${props.iE}`">
            <label :for="`recuperacion_${props.iE}`">Recuperacion</label>
        </div>
    </div>

</template>

<style scoped>
.cardEvaluacion {
    flex: 1 1 0;
    min-width: 200px;
    max-width: 300px;
    padding: 20px;
}

.contenedorTituloEvaluacion {

    margin: auto;
    display: flex;

}

.contendorAlumno {
    max-width: 69%;
    width: 69%;
    margin: auto;
    padding: 20px;

}

.suspenso {
    color: rgb(255, 0, 0);
    background-color: rgb(255, 228, 228);
}

.aprobado {
    color: rgb(0, 255, 0);
    background-color: rgb(214, 252, 230);
}

.suspensoColor {
    color: rgb(255, 0, 0);
}

.aprobadoColor {
    color: rgb(0, 255, 0);
}
</style>