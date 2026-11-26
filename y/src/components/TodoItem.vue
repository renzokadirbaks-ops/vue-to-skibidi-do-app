
<script setup>
const { taak } = defineProps({
  taak: Object
})
//pakt gebeurtenissen van bovenliggend component

const emit = defineEmits(['taak-voltooien', 'taak-verwijderen'])
</script>
//geeft gebeurtenissen aan een bovenliggend component

<template>
  <div class="flex items-center gap-3 my-2">
    <input
      type="checkbox"
      :checked="taak.voltooid"
      @change="emit('taak-voltooien', taak.id)"
    />
    //checkt verandering en stuurt het door aan een bovenliggend component

    <span :class="{ 'line-through': taak.voltooid }">
      {{ taak.naam }}
    </span>

    <button
      @click="emit('taak-verwijderen', taak.id)"
      class="text-red-600"
    >
      Verwijderen
    </button>
    // als je klikt dan verwijderd het de taak
  </div>
</template>
