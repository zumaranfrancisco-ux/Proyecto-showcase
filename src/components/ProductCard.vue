<template>
   <v-card class="h-100 text-center" variant="text">
<v-img :src= "product.image" height="200px">
<v-card-title>
    {{ product.title }}
</v-card-title>
<v-card-subtitle class="text-green text-display-medium">
    ${{ product.price }}
    <v-chip v-if="product.isNew" color="green" size="x-small" density="comfortable">Nuevo producto</v-chip>
</v-card-subtitle>
<v-card-actions>
    <v-btn size="small" variant="plain" block @click="toggleFavorito">
        <v-icon :color="esFavorito ? 'red' : 'gray'" :icon="esFavorito ? 'mdi-heart' : 'mdi-heart-outline'" >

        </v-icon>
    </v-btn>
</v-card-actions>
</v-img>


   </v-card>
</template>

<script setup>
import { useStore } from 'vuex';
import {defineProps, computed} from 'vue'

const store = useStore()

const props= defineProps({
    product :{
        type: Object,
        required: true
    }
})

const esFavorito = computed (() => store.getters['favoritos/esFavorito'](props.product._id))
const toggleFavorito = () =>{
    store.dispatch ('favoritos/toggleFavoritos', props.product)
}
</script>





<style scoped>
    
</style>