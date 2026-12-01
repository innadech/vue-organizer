<script>
import CategoryItem from './CategoryItem.vue'

export default {
  components: { CategoryItem },

  props: ['categories'],
}
</script>

<template>
  <div class="category-list tree categories">
    <CategoryItem />
  </div>
</template>
