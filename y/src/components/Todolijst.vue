
<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  taken: Array
})
//ontvangt taken van bovenliggend component
const emit = defineEmits(['taak-voltooien', 'taak-verwijderen'])
//geeft gebeurtenissen aan een bovenliggend component
</script>

<template>
  <div>
    <p v-if="taken.length === 0">
      Nog geen taken toegevoegd.
    </p>
    // tekst komt alleen als er geen taken zijn

    <TodoItem
      v-for="taak in taken"
      :key="taak.id"
      :taak="taak"
      @taak-voltooien="emit('taak-voltooien', $event)"
      @taak-verwijderen="emit('taak-verwijderen', $event)"
    />
    //voor elke taak een nieuwe TodoItem
  </div>
</template>
