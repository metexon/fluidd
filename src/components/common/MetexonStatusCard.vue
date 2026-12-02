<template>
  <collapsable-card
    :title="klippyState"
    :icon="cardIcon"
    :icon-color="cardIconColor"
  >
    <v-card-text>
      <v-row>
        <v-col
          v-if="showReconnect"
          cols="12"
          sm="auto"
        >
          <v-tooltip bottom>
            <template #activator="{ on, attrs }">
              <app-btn
                v-bind="attrs"
                block
                color="primary"
                :disabled="printerPrinting"
                v-on="on"
                @click="reconnect"
              >
                {{ $t('app.general.btn.reconnect') }}
              </app-btn>
            </template>
            <span>{{ $t(reconnectTooltip) }}</span>
          </v-tooltip>
        </v-col>
        <v-col
          cols="12"
          sm=""
        >
          <v-row>
            <v-col
              v-for="status in pnozStatuses"
              :key="status.message"
              cols="12"
            >
              <v-alert
                text
                dense
                :type="status.severity"
                class="ma-0"
              >
                <span>{{ $t(`app.pnoz.status.${status.message}`) }}</span>
              </v-alert>
            </v-col>
            <v-col
              v-if="printerPoweredOff"
              cols="12"
            >
              <v-alert
                text
                dense
                type="error"
                class="ma-0"
              >
                <span v-safe-html="$t('app.general.error.printer_powered_off')" />
              </v-alert>
            </v-col>
            <v-col
              v-else-if="klippyStateMessage !== 'Printer is ready' && !pnozHasError && !pnozShowsEnableHint"
              cols="12"
            >
              <v-alert
                text
                dense
                :type="klippyStarting ? 'info' : 'error'"
                class="ma-0"
              >
                <span v-safe-html="klippyStateMessage" />
                <v-progress-linear
                  v-if="klippyStarting"
                  class="mt-3"
                  color="info"
                  indeterminate
                  rounded
                  height="4"
                />
              </v-alert>
            </v-col>
            <v-col
              v-if="hasWarnings"
              cols="12"
            >
              <app-warnings />
            </v-col>
          </v-row>
        </v-col>
      </v-row>
    </v-card-text>
  </collapsable-card>
</template>

<script lang="ts">
import { Component, Mixins } from 'vue-property-decorator'
import StateMixin from '@/mixins/state'
import ServicesMixin from '@/mixins/services'
import type { PnozStatus } from '@/util/pnoz-status'

@Component({})
export default class MetexonStatusCard extends Mixins(StateMixin, ServicesMixin) {
  get pnozStatuses (): PnozStatus[] {
    return this.$typedGetters['sensors/getPnozStatuses']
  }

  get pnozHasError (): boolean {
    return this.pnozStatuses.some(status => status.severity === 'error')
  }

  get pnozMainEnabled (): boolean {
    return this.$typedGetters['sensors/getPnozMainEnabled']
  }

  get pnozShowsEnableHint (): boolean {
    return this.pnozStatuses.some(status => status.message === 'enable_machine')
  }

  get showReconnect (): boolean {
    return !this.klippyReady && this.pnozMainEnabled && !this.pnozHasError
  }

  get reconnectTooltip (): string {
    return this.klippyConnected
      ? 'app.general.tooltip.reload_restart_klipper'
      : 'app.general.tooltip.restart_klipper'
  }

  reconnect () {
    if (this.klippyConnected) {
      this.firmwareRestartKlippy()
    } else {
      this.serviceRestartKlipper()
    }
  }

  get cardIcon (): string {
    if (this.pnozStatuses.length) {
      return this.pnozHasError ? '$warning' : '$alertCircle'
    }

    return this.klippyStarting ? '$sync' : '$error'
  }

  get cardIconColor (): string {
    if (this.pnozStatuses.length) {
      return this.pnozHasError ? 'error' : 'info'
    }

    return this.klippyStarting ? 'info' : 'error'
  }
}
</script>
