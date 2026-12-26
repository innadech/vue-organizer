<script>
import CategoryItem from './CategoryItem.vue'

export default {
  components: { CategoryItem },

  props: ['categories'],

  emits: ['stuff-removed', 'stuffs-edited'],

  methods: {
    deleteCategoryById(id) {
      this.$emit(
        'categories-removed',
        this.categories.filter(category => category.id !== id),
      )
    },
    updateCategory(category) {
      const updated = this.categories.map(c =>
        c.id === category.id
          ? {
              id: c.id,
              caption: c.caption,
              isEditing: c.isEditing,
              id: category.id,
              caption: category.caption,
              isEditing: category.isEditing,
              isEditing: true,
            }
          : i,
      )
      this.$emit('category-edited', updated)
    },
  },
}
</script>

<template>
  <div class="category-list tree categories">
    <CategoryItem
      v-for="category of categories"
      :key="category.id"
      :stuff="category"
      v-on:category-deleted="deleteCategoryById($event)"
      v-on:category-edited="updateCategory($event)"
    />
  </div>
</template>
