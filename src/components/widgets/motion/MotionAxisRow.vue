<template>
  <tr
    class="motion-axis-row"
    :class="{ 'motion-axis-z-row': axis === 'Z' }"
  >
    <td
      v-for="distance of negativeDistances"
      :key="`negative-${distance}`"
      class="motion-axis-button-cell"
    >
      <app-btn
        :disabled="moveDisabled"
        :loading="isPrintZAdjustMode && hasWait($waits.onZAdjust)"
        small
        block
        @click="moveBy(-distance)"
      >
        -{{ distance }}
      </app-btn>
    </td>

    <td class="motion-axis-position">
      <app-text-field
        color="primary"
        :label="`${axis} [ ${livePosition.toFixed(precision)} ]`"
        :rules="[$rules.required, $rules.numberValid]"
        outlined
        persistent-placeholder
        hide-details
        dense
        small
        type="number"
        :disabled="positionDisabled"
        :readonly="isPrintOperation"
        :value="position.toFixed(precision)"
        @submit="moveTo(+$event)"
      />
      <div
        v-if="isPrintZAdjustMode"
        class="motion-axis-z-offset"
      >
        {{ $t('app.general.label.z_offset') }} {{ zOffset.toFixed(3) }} mm
      </div>
    </td>

    <td
      v-for="distance of distances"
      :key="`positive-${distance}`"
      class="motion-axis-button-cell"
    >
      <app-btn
        :disabled="moveDisabled"
        :loading="isPrintZAdjustMode && hasWait($waits.onZAdjust)"
        small
        block
        @click="moveBy(distance)"
      >
        +{{ distance }}
      </app-btn>
    </td>

    <td class="motion-axis-home">
      <app-btn
        :disabled="!klippyReady || isPrintOperation"
        :loading="hasWait(wait)"
        :color="!homed ? 'primary' : undefined"
        small
        block
        @click="home"
      >
        <v-icon
          small
          class="mr-1"
        >
          $home
        </v-icon>
        {{ axis }}
      </app-btn>
    </td>
  </tr>
</template>

<script lang="ts">
import { Component, Mixins, Prop } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import ToolheadMixin from '@/mixins/toolhead'

type Axis = 'X' | 'Y' | 'Z'

const axisIndexMap: Record<Axis, number> = { X: 0, Y: 1, Z: 2 }

@Component({})
export default class MotionAxisRow extends Mixins(StateMixin, ToolheadMixin) {
  @Prop({ type: String, required: true })
  readonly axis!: Axis

  get axisIndex (): number {
    return axisIndexMap[this.axis]
  }

  get precision (): number {
    return this.axis === 'Z' ? 3 : 2
  }

  get distances (): number[] {
    return this.axis === 'Z'
      ? this.isPrintZAdjustMode
        ? this.$typedState.config.uiSettings.general.motionPrintZAdjustDistances
        : this.$typedState.config.uiSettings.general.motionZMoveDistances
      : this.$typedState.config.uiSettings.general.motionXYMoveDistances
  }

  get isPrintOperation (): boolean {
    return this.printerPrinting || this.printerPaused
  }

  get isPrintZAdjustMode (): boolean {
    return this.axis === 'Z' && this.isPrintOperation
  }

  get negativeDistances (): number[] {
    return [...this.distances].sort((a, b) => b - a)
  }

  get rate (): number {
    return this.axis === 'Z'
      ? this.$typedState.config.uiSettings.general.defaultToolheadZSpeed
      : this.$typedState.config.uiSettings.general.defaultToolheadXYSpeed
  }

  get homed (): boolean {
    return this.axis === 'X'
      ? this.xHomed
      : this.axis === 'Y'
        ? this.yHomed
        : this.zHomed
  }

  get wait (): string {
    return this.axis === 'X'
      ? this.$waits.onHomeX
      : this.axis === 'Y'
        ? this.$waits.onHomeY
        : this.$waits.onHomeZ
  }

  get gcodePosition (): number {
    return this.$typedState.printer.printer.gcode_move.gcode_position[this.axisIndex]
  }

  get toolheadPosition (): number {
    return this.$typedState.printer.printer.toolhead.position[this.axisIndex]
  }

  get livePosition (): number {
    return this.$typedState.printer.printer.motion_report?.live_position[this.axisIndex] ?? 0
  }

  get position (): number {
    return this.$typedState.config.uiSettings.general.useGcodeCoords
      ? this.gcodePosition
      : this.toolheadPosition
  }

  get zOffset (): number {
    return this.$typedState.printer.printer.gcode_move.homing_origin[2]
  }

  get positionDisabled (): boolean {
    return !this.klippyReady || !this.homed || this.isPrintOperation
  }

  get moveDisabled (): boolean {
    if (this.isPrintZAdjustMode) {
      return !this.klippyReady || !this.homed || this.hasWait(this.$waits.onZAdjust)
    }

    return !this.klippyReady || this.isPrintOperation || !this.homed
  }

  moveBy (distance: number) {
    if (this.isPrintZAdjustMode) {
      const direction = distance > 0 ? '+' : ''
      this.sendGcode(
        `SET_GCODE_OFFSET Z_ADJUST=${direction}${distance} MOVE=1 MOVE_SPEED=${this.rate}`,
        this.$waits.onZAdjust
      )
      return
    }

    this.sendMoveGcode({ [this.axis]: distance }, this.rate)
  }

  moveTo (position: number) {
    if (this.position !== position) {
      this.sendMoveGcode({ [this.axis]: position }, this.rate, true)
    }
  }

  home () {
    this.sendGcode(`G28 ${this.axis}`, this.wait)
  }
}
</script>

<style lang="scss" scoped>
.motion-axis-row > td {
  padding: 0 2px;
  vertical-align: top;
}

.motion-axis-row + .motion-axis-row > td {
  padding-top: 6px;
}

.motion-axis-z-row > td {
  height: 60px;
}

.motion-axis-button-cell > .v-btn,
.motion-axis-home > .v-btn {
  margin-top: 6px;
}

.motion-axis-button-cell {
  width: 68px;
}

.motion-axis-position {
  box-sizing: border-box;
  width: 220px;
  padding-right: 16px !important;
  padding-left: 16px !important;
  text-align: center;
}

.motion-axis-position :deep(.v-input) {
  display: inline-flex;
  width: 160px;
}

.motion-axis-z-offset {
  margin-top: 2px;
  color: var(--v-secondary-base);
  font-size: 0.75rem;
}

.motion-axis-home {
  width: 92px;
}
</style>
