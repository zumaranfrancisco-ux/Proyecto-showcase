<template>
<div>
    <v-row>
        <v-select label="Categoría" :items="categoriasItems" data-cy="category-filter" @update:model-value="onCategoria">

        </v-select>
        <v-col cols="12" md="3">

            <v-number-input :min="0" label="Precio Mínimo" :model-value="precioMin" @update:model-value="onPrecioMin"></v-number-input >
        </v-col>
        <v-col cols="12" md="3">

            <v-number-input :min="0" label="Precio Máximo" :model-value="precioMax" @update:model-value="onPrecioMax"></v-number-input >
        </v-col>
        <v-col cols="12" md="3">
<v-btn @click="resetFiltros" text="Limpiar filtros" block></v-btn>
        </v-col>
    </v-row>
    <p> Favoritos :{{ totalFavoritos }}</p>
    <div v-if="loading">Cargando productos...</div>
    <div v-else-if="error">{{ error }}</div>
    <ProducList v-else :products="productosFiltrados"/>
</div>




</template>

<script setup>
import ProducList from '@/components/ProducList.vue';
import { useStore } from 'vuex';
import {  onMounted, computed } from 'vue';



const store = useStore()

const loading = computed(() => store.state.productos.loading)

const error = computed(() => store.state.productos.error)

const productosFiltrados = computed (() => store.getters['filtros/productosFiltrados'])

const precioMin = computed (() => store.state.filtros.precioMin)
const precioMax = computed (() => store.state.filtros.precioMax)

const categorias = computed (() => [
... new Set(store.state.productos.productos.map(producto => producto.category))
]
)
console.log(categorias)

const categoriasItems = computed (() => [{title:'Todas', value:null},
... categorias.value.map(categoria => ({title: categoria, value: categoria}))
])

//actualizar filtro
const onCategoria = (val) => store.commit('filtros/SET_CATEGORIA', val || null)
const onPrecioMin = (val) => store.commit('filtros/SET_PRECIO_MIN', Number(val))
const onPrecioMax = (val) => store.commit('filtros/SET_PRECIO_MAX', Number(val))
const resetFiltros = () =>{
    store.commit('filtros/RESET_FILTROS')
    store.commit('filtros/SET_PRECIO_MAX', Math.max(...store.state.productos.productos.map(producto => producto.price)))
}


const totalFavoritos = computed (() => store.getters['favoritos/totalFavoritos'])

onMounted(async() => {
    await store.dispatch('productos/fetchProducts')
    store.commit('filtros/SET_PRECIO_MAX', Math.max(...store.state.productos.productos.map(producto => producto.price)))
})
</script>
