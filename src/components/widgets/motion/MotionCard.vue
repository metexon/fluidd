<template>
  <collapsable-card
    :title="$t('app.general.title.motion')"
    icon="$motion"
    draggable
    layout-path="dashboard.motion-card"
    menu-breakpoint="lg"
  >
    <motion />
  </collapsable-card>
</template>

<script lang="ts">
import { Component, Vue } from 'vue-property-decorator'
import Motion from './Motion.vue'

@Component({
  components: {
    Motion
  }
})
export default class MotionCard extends Vue {
}
</script>
