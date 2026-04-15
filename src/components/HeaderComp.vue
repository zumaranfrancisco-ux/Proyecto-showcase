
<script setup>
import { useTheme } from 'vuetify';
import {ref} from 'vue';
import { defineEmits } from 'vue';
const systemTheme = useTheme().global.name.value
const theme = ref(systemTheme)
const emit = defineEmits(['changeTheme'])
const onClick = () => {
   theme.value = theme.value === 'light' ? 'dark' : 'light'
   emit('changeTheme', theme.value)
}
</script>


<template>
   <v-app-bar>
      <v-container class="d-flex align-center">
 <v-app-bar-title text="Product Showcase"/>
<v-btn @click="onClick" :icon=" theme === 'light' ? 'mdi-weather-sunny' : 'mdi-weather-night'   ">

</v-btn>
      </v-container>
   
   </v-app-bar>
</template>




<style scoped>
    
</style>