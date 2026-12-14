
<script setup>
const { taak } = defineProps({
  taak: Object
})
// Pakt gegevens van een bovenliggend component

const emit = defineEmits(['taak-voltooien', 'taak-verwijderen'])
// Geeft gebeurtenissen door aan een bovenliggend component
</script>

<template>
  <div class="flex items-center gap-3 my-2">
    <input
      type="checkbox"
      :checked="taak.voltooid"
      @change="emit('taak-voltooien', taak.id)"
    />
    <!-- Checkt verandering en stuurt deze door aan een bovenliggend component -->

    <span :class="{ 'line-through': taak.voltooid }">
      {{ taak.naam }}
    </span>

    <button
      @click="emit('taak-verwijderen', taak.id)"
      class="text-red-600"
    >
      Verwijderen
    </button>
    <!-- Als je klikt, wordt de taak verwijderd -->
  </div>
</template>
