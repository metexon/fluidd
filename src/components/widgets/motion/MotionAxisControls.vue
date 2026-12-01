<template>
  <div class="motion-axis-controls">
    <table class="motion-axis-table">
      <thead>
        <tr>
          <th :colspan="homeAllOffset" />
          <th class="motion-axis-home-all">
            <app-btn
              :disabled="!klippyReady || printerPrinting || printerPaused"
              :loading="hasWait($waits.onHomeAll)"
              :color="!allHomed ? 'primary' : undefined"
              small
              block
              @click="homeAll"
            >
              <v-icon
                small
                class="mr-1"
              >
                $home
              </v-icon>
              {{ $t('app.tool.btn.home_all') }}
            </app-btn>
          </th>
        </tr>
      </thead>
      <tbody>
        <motion-axis-row axis="X" />
        <motion-axis-row axis="Y" />
        <motion-axis-row axis="Z" />
      </tbody>
    </table>
  </div>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'
import MotionAxisRow from './MotionAxisRow.vue'

@Component({
  components: {
    MotionAxisRow
  }
})
export default class MotionAxisControls extends Mixins(StateMixin, ToolheadMixin) {
  get homeAllOffset (): number {
    const distances: number[] = this.$typedState.config.uiSettings.general.motionXYMoveDistances

    return distances.length * 2 + 1
  }
}
</script>

<style lang="scss" scoped>
.motion-axis-controls {
  overflow-x: auto;
}

.motion-axis-table {
  border-collapse: collapse;
  border-spacing: 0;
}

.motion-axis-table th {
  padding: 0 2px;
  vertical-align: middle;
}

.motion-axis-home-all {
  width: 92px;
}
</style>
