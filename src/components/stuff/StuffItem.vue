<script>
export default {
  props: ['stuff'],

  emits: ['stuff-deleted', 'stuff-edited'],

  data() {
    return {
      localStuff: { ...this.stuff },
    }
  },

  methods: {
    saveEdited() {
      this.localStuff.isEditing = false
      this.$emit('stuff-edited', { ...this.localStuff })
    },
  },
}
</script>

<template>
  <div class="stuff-item item-row">
    <span>{{ stuff.caption }}</span>
    <span v-if="localStuff.isEditing">
      <input
        v-bind:value="localStuff.caption"
        v-on:input="localStuff.caption = $event.target.value"
      />
      <button v-on:click="saveEdited">OK</button>
    </span>
    <span v-else>
      <span>{{ localStuff.caption }}</span>
      <button v-on:click="localStuff.isEditing = true" type="button">
        Edit
      </button>
    </span>
    <button v-on:click="$emit('stuff-deleted', localStuff.id)">
      Delete Stuff
    </button>
  </div>
</template>
