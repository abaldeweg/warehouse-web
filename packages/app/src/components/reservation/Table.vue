<script setup lang="ts">
import type { Book } from '@/types/model/book'
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const props = defineProps<{
  products: Book[]
  deletedIds?: string[]
}>()

const emit = defineEmits<{
  (event: 'remove'): void
  (event: 'remove-product', productId: string): void
  (event: 'undo-remove-product', productId: string): void
}>()

const { t } = useI18n()

const catalog = import.meta.env.VITE_CATALOG

const currency = (number: number): string => {
  return new Intl.NumberFormat(navigator.language, {
    style: 'currency',
    currency: 'EUR',
  }).format(number)
}

const isDeleted = (id: string): boolean => props.deletedIds?.includes(id) ?? false

const sum = computed(() => {
  return props.products.reduce((prev, cur) => {
    return isDeleted(cur.id) ? prev : prev + cur.price
  }, 0)
})
</script>

<template>
  <h2 class="h2">{{ $t('products') }}</h2>

  <BAlert v-if="products.length === 0" type="warning">
    <div class="table_alert">
      {{ $t('no_products_in_reservation_found') }}
      <BButton design="text_danger" @click="emit('remove')" :style="{ float: 'right' }">{{
        t('delete_reservation')
      }}</BButton>
    </div>
  </BAlert>

  <div class="overflow-auto" v-else>
    <table class="w-full">
      <thead>
        <tr>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('title') }}</th>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('author') }}</th>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('genre') }}</th>
          <th class="alignRight border-b border-outline-low align-top p-2.5 text-left">{{ $t('price') }}</th>
          <th class="alignRight border-b border-outline-low align-top p-2.5 text-left" width="24"></th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="product in products" :key="product.id">
          <td class="border-b border-outline-low align-top p-2.5">
            <a :href="catalog + '/book/' + product.id" :class="{ 'text-red-900 line-through': isDeleted(product.id) }">
              {{ product.title }}
            </a>
            <span v-if="product.sold"> - {{ $t('sold') }}</span>
            <span v-if="product.removed"> - {{ $t('removed') }}</span>
          </td>
          <td class="border-b border-outline-low align-top p-2.5" :class="{ 'text-red-900 line-through': isDeleted(product.id) }">{{ product.author.surname }}, {{ product.author.firstname }}</td>
          <td class="border-b border-outline-low align-top p-2.5" :class="{ 'text-red-900 line-through': isDeleted(product.id) }">{{ product.genre.name }}</td>
          <td class="alignRight border-b border-outline-low align-top p-2.5" :class="{ 'text-red-900 line-through': isDeleted(product.id) }">{{ currency(product.price) }}</td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">
            <BTooltip v-if="isDeleted(product.id)" position="left" :text="t('restore_product')">
              <BMaterialIcon @click="emit('undo-remove-product', product.id)" hover color="var(--color-green-900)">undo
              </BMaterialIcon>
            </BTooltip>
            <BTooltip v-else position="left" :text="t('remove_from_reservation')">
              <BMaterialIcon @click="emit('remove-product', product.id)" hover color="var(--color-red-900)">cancel
              </BMaterialIcon>
            </BTooltip>
          </td>
        </tr>
      </tbody>

      <tfoot class="sum">
        <tr>
          <td colspan="3" class="border-b border-outline-low align-top p-2.5">
            {{ $t('grand_total') }}
          </td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">{{ currency(sum) }}</td>
          <td class="border-b border-outline-low align-top p-2.5"></td>
        </tr>
      </tfoot>
    </table>
  </div>
</template>

<style scoped>
.sum {
  font-weight: bold;
}

.alignRight {
  text-align: right;
}

.table_alert {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
