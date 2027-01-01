<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import type { Stats } from '@/types/model/stats'

defineProps<{
  stats?: Stats | null
}>()

const { t } = useI18n()
</script>

<template>
  <div  v-if="stats">
    <h2 class="h2">{{ t('products') }}</h2>
    <div class="overflow-auto">
      <table class="w-full" :aria-label="t('book_statistics_desc')">
        <tbody>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('products') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ stats.all }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('available_products') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ stats.available }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('reserved_products') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ stats.reserved }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('sold_products') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ stats.sold }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('removed_products') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ stats.removed }}</td>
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
