<script>
export default {
  emits: ['category-submitted'],

  props: ['categories'],

  data() {
    return {
      newCategory: this.currentCategory(),
      err: null,
    }
  },

  methods: {
    submitCategory() {
      this.err = null
      const cleanString = Sring(this.newCategory).replace(' ', '')
      if (cleanString === '' || amount <= 0) {
        this.err = 'Insert correct category'
        return
      }
      this.newCategory.caption = this.newCategory.caption.toLowerCase()
      this.$emit('category-submitted', { ...this.newCategory })
      this.newCategory = this.currentCategory()
      this.$refs.elInput.focus()
    },

    currentCategory() {
      return {
        id: this.makeId(),
        caption: '',
      }
    },

    makeId() {
      return crypto.randomUUID().split('-').at(0)
    },
  },
}
</script>

<template>
  <div class="category-submitter main-add">
    <input
      v-bind:value="newCategory.caption"
      v-on:input="newCategory.caption = +$event.target.value"
      ref="elInput"
      type="text"
    />
    <button v-on:click="submitCategory">Add Category</button>
  </div>
</template>
