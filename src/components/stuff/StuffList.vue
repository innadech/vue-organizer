<script>
import StuffItem from './stuff/StuffItem.vue'
export default {
  components: { StuffItem },
  props: ['stuffs'],

  emits: ['stuff-removed', 'stuffs-edited'],

  methods: {
    deleteStuffById(id) {
      this.$emit(
        'stuffs-removed',
        this.stuffs.filter(stuff => stuff.id !== id),
      )
    },
    updateStuff(stuff) {
      // const updated = this.pets.map(p =>
      //   p.id === pet.id ? { ...p, ...pet, isEditing: true } : p
      // )
      const updated = this.stuffs.map(s =>
        s.id === stuff.id
          ? {
              id: s.id,
              caption: s.caption,
              isEditing: s.isEditing,
              id: stuff.id,
              caption: stuff.caption,
              isEditing: stuff.isEditing,
              isEditing: true,
            }
          : i,
      )
      this.$emit('stuff-edited', updated)
    },
  },
}
</script>

<template>
  <div class="stuff-list item-list">
    <StuffItem
      v-for="stuff of stuffs"
      :key="stuff.id"
      :stuff="stuff"
      v-on:stuff-deleted="deleteStuffById($event)"
      v-on:stuff-edited="updateStuff($event)"
    />
  </div>
</template>
