<template>
  <div :class="['motion-visual-controls', { 'motion-visual-controls--print-adjust': isPrintZAdjustMode }]">
    <template v-if="!isPrintZAdjustMode">
      <div class="motion-y motion-y-negative">
        <app-btn
          v-for="distance of orderedYDistances"
          :key="`y-negative-${distance}`"
          :disabled="axisDisabled(yHomed)"
          small
          block
          @click="moveBy('Y', -distance)"
        >
          <v-icon small>
            $up
          </v-icon>
          {{ distance }}
        </app-btn>
      </div>

      <div class="motion-x motion-x-positive">
        <app-btn
          v-for="distance of orderedXDistances"
          :key="`x-positive-${distance}`"
          :disabled="axisDisabled(xHomed)"
          small
          @click="moveBy('X', distance)"
        >
          <v-icon small>
            $left
          </v-icon>
          {{ distance }}
        </app-btn>
      </div>

      <img
        class="motion-bed-placeholder"
        src="/img/motion/matrix-from-top.svg"
        alt="Bedslinger printer viewed from above"
      >

      <div class="motion-x motion-x-negative">
        <app-btn
          v-for="distance of orderedXDistances"
          :key="`x-negative-${distance}`"
          :disabled="axisDisabled(xHomed)"
          small
          @click="moveBy('X', -distance)"
        >
          {{ distance }}
          <v-icon small>
            $right
          </v-icon>
        </app-btn>
      </div>

      <div class="motion-y motion-y-positive">
        <app-btn
          v-for="distance of orderedYDistances"
          :key="`y-positive-${distance}`"
          :disabled="axisDisabled(yHomed)"
          small
          block
          @click="moveBy('Y', distance)"
        >
          {{ distance }}
          <v-icon small>
            $down
          </v-icon>
        </app-btn>
      </div>
    </template>

    <div class="motion-z">
      <div>
        <app-btn
          v-for="distance of zUpDistances"
          :key="`z-positive-${distance}`"
          :disabled="zDisabled"
          :loading="isPrintZAdjustMode && hasWait($waits.onZAdjust)"
          small
          block
          @click="moveBy('Z', distance)"
        >
          <v-icon small>
            $up
          </v-icon>
          {{ distance }}
        </app-btn>
      </div>
      <span class="motion-z-label">Z</span>
      <div>
        <app-btn
          v-for="distance of zDistances"
          :key="`z-negative-${distance}`"
          :disabled="zDisabled"
          :loading="isPrintZAdjustMode && hasWait($waits.onZAdjust)"
          small
          block
          @click="moveBy('Z', -distance)"
        >
          {{ distance }}
          <v-icon small>
            $down
          </v-icon>
        </app-btn>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'

type Axis = 'X' | 'Y' | 'Z'

@Component({})
export default class MotionVisualControls extends Mixins(StateMixin, ToolheadMixin) {
  get xDistances (): number[] {
    return this.$typedState.config.uiSettings.general.motionXYMoveDistances
  }

  get yDistances (): number[] {
    return this.xDistances
  }

  get zDistances (): number[] {
    return this.isPrintZAdjustMode
      ? this.$typedState.config.uiSettings.general.motionPrintZAdjustDistances
      : this.$typedState.config.uiSettings.general.motionZMoveDistances
  }

  get isPrintZAdjustMode (): boolean {
    return this.printerPrinting || this.printerPaused
  }

  get zDisabled (): boolean {
    return !this.klippyReady || !this.zHomed ||
      (this.isPrintZAdjustMode && this.hasWait(this.$waits.onZAdjust))
  }

  get zUpDistances (): number[] {
    return [...this.zDistances].sort((a, b) => b - a)
  }

  get orderedXDistances (): number[] {
    return [...this.xDistances].sort((a, b) => a - b)
  }

  get orderedYDistances (): number[] {
    return [...this.yDistances].sort((a, b) => a - b)
  }

  axisDisabled (homed: boolean): boolean {
    return !this.klippyReady || this.isPrintZAdjustMode || !homed
  }

  moveBy (axis: Axis, distance: number) {
    const rate = axis === 'Z'
      ? this.$typedState.config.uiSettings.general.defaultToolheadZSpeed
      : this.$typedState.config.uiSettings.general.defaultToolheadXYSpeed

    if (axis === 'Z' && this.isPrintZAdjustMode) {
      const direction = distance > 0 ? '+' : ''
      this.sendGcode(
        `SET_GCODE_OFFSET Z_ADJUST=${direction}${distance} MOVE=1 MOVE_SPEED=${rate}`,
        this.$waits.onZAdjust
      )
      return
    }

    this.sendMoveGcode({ [axis]: distance }, rate)
  }
}
</script>

<style lang="scss" scoped>
.motion-visual-controls {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 68px minmax(130px, 260px) 68px 24px 82px minmax(0, 1fr);
  grid-template-rows: auto minmax(120px, 1fr) auto;
  column-gap: 6px;
  row-gap: 6px;
  align-items: center;
}

.motion-y {
  grid-column: 3;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 68px;
  gap: 6px;
  justify-content: center;
}

.motion-y-negative {
  grid-row: 1;
}

.motion-y-positive {
  grid-row: 3;
}

.motion-x {
  display: grid;
  gap: 6px;
  align-content: center;
  justify-items: center;
}

.motion-x-positive {
  grid-column: 2;
  grid-row: 2;
}

.motion-x-negative {
  grid-column: 4;
  grid-row: 2;
}

.motion-x :deep(.v-btn) {
  width: 68px;
}

.motion-bed-placeholder {
  grid-column: 3;
  grid-row: 2;
  display: block;
  width: 100%;
  max-width: 260px;
  height: auto;
}

.motion-z {
  grid-column: 6;
  grid-row: 1 / 4;
  display: grid;
  gap: 8px;
  align-items: center;
}

.motion-z > div {
  display: grid;
  gap: 6px;
}

.motion-z-label {
  text-align: center;
  font-size: 1.25rem;
  font-weight: 500;
}

.motion-visual-controls--print-adjust {
  grid-template-columns: 82px;
  grid-template-rows: auto;
  justify-content: center;
}

.motion-visual-controls--print-adjust .motion-z {
  grid-column: 1;
  grid-row: 1;
}

@media (max-width: 959px) {
  .motion-visual-controls {
    grid-template-columns: 68px minmax(130px, 260px) 68px;
  }

  .motion-x-positive {
    grid-column: 1;
  }

  .motion-y,
  .motion-bed-placeholder {
    grid-column: 2;
  }

  .motion-x-negative {
    grid-column: 3;
  }

  .motion-z {
    grid-column: 1 / 4;
    grid-row: 4;
    grid-template-columns: 1fr auto 1fr;
  }

  .motion-z > div {
    grid-auto-flow: column;
    grid-template-columns: repeat(auto-fit, minmax(52px, 1fr));
  }
}
</style>
