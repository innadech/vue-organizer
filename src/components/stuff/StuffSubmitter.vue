<script>
export default {
  emits: ['stuff-submitted'],

  props: ['stuffs'],

  data() {
    return {
      newStuff: this.currentStuff(),
      err: null,
    }
  },

  methods: {
    submitStuff() {
      this.err = null
      const cleanString = Sring(this.newStuff).replace(' ', '')
      if (cleanString === '' || amount <= 0) {
        this.err = 'Insert correct stuff'
        return
      }
      this.newStuff.caption = this.newStuff.caption.toLowerCase()
      this.$emit('stuff-submitted', { ...this.newStuff })
      this.newStuff = this.currentStuff()
      this.$refs.elInput.focus()
    },

    currentStuff() {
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
  <div class="stuff-submitter add-row">
    <input
      v-bind:value="newStuff.caption"
      v-on:input="newStuff.caption = +$event.target.value"
      ref="elInput"
      type="text"
    />
    <button v-on:click="submitStuff">Add Stuff</button>
  </div>
</template>
