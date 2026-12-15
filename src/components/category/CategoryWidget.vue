<script>
import CategoryList from './CategoryList.vue'
import CategorySubmitter from './CategorySubmitter.vue'

export default {
  components: { CategoryList, CategorySubmitter },

  data() {
    return {
      categories: [
        {
          id: 101,
          name: 'Smartphones',
          stuffs: [
            { id: 1001, name: 'iPhone 15' },
            { id: 1002, name: 'Samsung Galaxy S25' },
            { id: 1003, name: 'Google Pixel 8' },
          ],
        },
      ],
    }
  },
}
</script>

<template>
  <div class="category-widget container">
    <h1>Categories</h1>

    <CategoryList v-bind:categories="categories" />

    <CategorySubmitter v-on:category-submitted="console.log" />
  </div>
</template>
