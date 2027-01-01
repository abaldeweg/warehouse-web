<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import type { Branch } from '@/types/model/branch'
import { usePrice } from '@/composables/branch/usePrice'
import { onMounted } from 'vue'

const props = defineProps<{ branch: Branch }>()

const { t } = useI18n()

const { pricelist, sections, parse } = usePrice()

onMounted((): void => {
  pricelist.value = parse(props.branch.pricelist)
})
</script>

<template>
  <BContainer size="m">
    <div class="overflow-auto">
      <table class="w-full" :aria-label="t('branch')">
        <tbody>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('name_of_branch') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ branch.name }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('price_steps') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ branch.steps }}</td>
          </tr>
          <tr v-if="branch.ordering">
            <td class="border-b border-outline-low align-top p-2.5">{{ t('book_ordering') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ branch.ordering }}</td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('is_public') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">
              <BMaterialIcon v-if="branch.public">check_circle</BMaterialIcon>
              <BMaterialIcon v-else>cancel</BMaterialIcon>
            </td>
          </tr>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('activate_cart') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">
              <BMaterialIcon v-if="branch.cart">check_circle</BMaterialIcon>
              <BMaterialIcon v-else>cancel</BMaterialIcon>
            </td>
          </tr>
          <tr v-if="branch.content">
            <td class="border-b border-outline-low align-top p-2.5">{{ t('content') }}</td>
            <td class="border-b border-outline-low align-top p-2.5">{{ branch.content }}</td>
          </tr>
          <tr v-if="branch.mail_reservation">
            <td class="border-b border-outline-low align-top p-2.5">{{ t('mail_reservation') }}</td>
            <td class="border-b border-outline-low align-top p-2.5">{{ branch.mail_reservation }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </BContainer>

  <BContainer size="m">
    <div class="overflow-auto">
      <table class="w-full">
        <tbody>
          <tr>
            <td class="border-b border-outline-low align-top p-2.5">{{ t('base_price') }}</td>
            <td class="alignRight border-b border-outline-low align-top p-2.5">{{ pricelist.base }} EUR</td>
          </tr>
        </tbody>
      </table>
    </div>

    <div v-for="section in sections" :key="section.label">
      <div class="overflow-auto" v-if="section.entries.length">
        <table class="w-full">
          <thead>
            <tr>
              <th class="border-b border-outline-low align-top p-2.5 text-left">{{ section.label }}</th>
              <th class="alignRight border-b border-outline-low align-top p-2.5 text-left">{{ t('price') }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="entry in section.entries" :key="entry.key">
              <td class="border-b border-outline-low align-top p-2.5">{{ entry.key }}</td>
              <td class="alignRight border-b border-outline-low align-top p-2.5">{{ entry.value }} EUR</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </BContainer>
</template>

<style scoped>
.alignRight {
  text-align: right;
}
</style>
