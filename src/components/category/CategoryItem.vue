<script>
export default {
  props: ['category'],

  emits: ['category-deleted', 'category-edited'],

  data() {
    return {
      localCategory: { ...this.category },
    }
  },

  methods: {
    saveEdited() {
      this.localCategory.isEditing = false
      this.$emit('category-edited', { ...this.localCategory })
    },
  },
}
</script>

<template>
  <div class="category-item category">
    <div class="category-header">
      <span v-if="localCategory.isEditing">
        <input
          v-bind:value="localCategory.caption"
          v-on:input="localCategory.caption = $event.target.value"
        />
        <button v-on:click="saveEdited">OK</button>
      </span>
      <span v-else>
        <span class="category-title">Android</span>
        <button v-on:click="localCategory.isEditing = true">Edit</button>
      </span>
      <button>Delete</button>
    </div>

    <StuffWidget />
  </div>
</template>
