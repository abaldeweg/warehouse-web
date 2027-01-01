<script setup lang="ts">
import type { Book } from '@/types/model/book'
import { computed } from 'vue'

const props = defineProps<{ products: Book[] }>()

const currency = (number: number): string => {
  return new Intl.NumberFormat(navigator.language, {
    style: 'currency',
    currency: 'EUR',
  }).format(number)
}

const sum = computed(() => {
  return props.products.reduce((prev, cur) => {
    return prev + cur.price
  }, 0)
})
</script>

<template>
  <h2 class="h2">{{ $t('products') }}</h2>

  <div class="overflow-auto">
    <table class="w-full">
      <thead>
        <tr>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('title') }}</th>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('author') }}</th>
          <th class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('genre') }}</th>
          <th class="alignRight border-b border-outline-low align-top p-2.5 text-left">{{ $t('price') }}</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(product, index) in products" :key="index">
          <td class="border-b border-outline-low align-top p-2.5">
            {{ product.title }}
          </td>
          <td class="border-b border-outline-low align-top p-2.5">{{ product.author.surname }}, {{ product.author.firstname }}</td>
          <td class="border-b border-outline-low align-top p-2.5">{{ product.genre.name }}</td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">{{ currency(product.price) }}</td>

        </tr>
      </tbody>

      <tfoot class="sum">
        <tr>
          <td colspan="3" class="border-b border-outline-low align-top p-2.5">
            {{ $t('grand_total') }}
          </td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">{{ currency(sum) }}</td>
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
</style>
