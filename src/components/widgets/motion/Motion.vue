<template>
  <div>
    <template v-if="!printerPrinting && !printerPaused">
      <v-card-text>
        <motion-visual-controls />
      </v-card-text>

      <v-divider />
    </template>

    <v-card-text>
      <motion-axis-controls />
    </v-card-text>

    <v-divider />

    <v-card-text>
      <extruder-moves v-if="hasExtruder" />
      <speed-and-flow-adjust />
    </v-card-text>
  </div>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'
import MotionVisualControls from './MotionVisualControls.vue'
import MotionAxisControls from './MotionAxisControls.vue'
import ExtruderMoves from '@/components/widgets/toolhead/ExtruderMoves.vue'
import SpeedAndFlowAdjust from '@/components/widgets/toolhead/SpeedAndFlowAdjust.vue'

@Component({
  components: {
    MotionVisualControls,
    MotionAxisControls,
    ExtruderMoves,
    SpeedAndFlowAdjust
  }
})
export default class Motion extends Mixins(StateMixin, ToolheadMixin) {
}
</script>
