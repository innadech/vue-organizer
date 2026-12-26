<script>
import StuffSubmitter from './StuffSubmitter.vue'
import StuffList from './StuffList.vue'

export default {
  components: { StuffSubmitter, StuffList },
  data() {
    return {
      stuffs: [
        {
          id: 1,
          caption: 'Smartphones',
        },
      ],
    }
  },
}
</script>

<template>
  <div class="stuff-widget">
    <StuffList v-bind:stuffs="stuffs" />
    <StuffSubmitter v-on:stuff-submitted="stuffs.push($event)" />
  </div>
</template>
