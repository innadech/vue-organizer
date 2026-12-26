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
          caption: 'Smartphones',
          stuffs: [
            { id: 1001, caption: 'iPhone 15' },
            { id: 1002, caption: 'Samsung Galaxy S25' },
            { id: 1003, caption: 'Google Pixel 8' },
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

    <CategorySubmitter v-on:category-submitted="categories.push($event)" />
  </div>
</template>
