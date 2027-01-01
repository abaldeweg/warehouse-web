<script setup lang="ts">
import { useI18n } from 'vue-i18n'

defineProps<{
  countAllReservations?: number
  countOpenReservations?: number
  countOutdatedReservations?: number
}>()

const { t } = useI18n()
</script>

<template>
    <h2 class="h2">{{ t('reservations') }}</h2>
    <div class="overflow-auto">
      <table class="w-full" :aria-label="t('reservations_statistics_desc')">
        <tbody>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('total') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ countAllReservations }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('new') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ countOpenReservations }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('outdated') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ countOutdatedReservations }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="mt-l">
      <RouterLink :to="{ name: 'reservation' }" >{{ t('view_all_reservations') }}</RouterLink>
    </div>
</template>

<style scoped>
.alignRight {
  text-align: right;
}
</style>
