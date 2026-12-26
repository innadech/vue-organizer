<script>
import CategorySubmitter from './CategorySubmitter.vue'
import CategoryList from './CategoryList.vue'

export default {
  components: { CategorySubmitter, CategoryList },

  data() {
    return {
      categories: [
        {
          id: 100,
          name: 'Smartphones',
          stuffs: [
            { id: 1, caption: 'iPhone 15' },
            { id: 2, caption: 'Samsung Galaxy S25' },
            { id: 3, caption: 'Google Pixel 8' },
          ],
        },
      ],
    }
  },
}
</script>

<!-- <template>
  <CategorySubmitter v-on:category-submitted="categories.push($event)" />
  <CategoryList v-bind:categories="categories" />
</template> -->

<template>
  <div class="container">
    <h1>Categories</h1>
    <div class="tree categories">
      <div class="category">
        <CategoryList
          v-bind:categories="categories"
          v-on:categories-edited="categories = $event"
          v-on:categories-removed="categories = $event"
        />
        <CategorySubmitter
          v-bind:categories="categories"
          v-on:category-submitted="$emit('submitted', $event)"
        />
      </div>
    </div>
  </div>
</template>
