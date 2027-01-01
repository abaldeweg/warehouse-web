<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import type { Stats } from '@/types/model/stats'

defineProps<{ stats: Stats | null }>()

const { t } = useI18n()
</script>

<template>
  <div v-if="stats" >
    <h2 class="h2">{{ t('storage') }}</h2>
    <div class="overflow-auto">
      <table class="w-full" :aria-label="t('storage_statistics_desc')">
        <tbody>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('storage_usage_cover') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ (stats.storage / 1024).toFixed(2) }} GB</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.alignRight {
  text-align: right;
}
</style>
