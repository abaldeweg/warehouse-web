<script setup lang="ts">
import { useInventory } from '@/composables/inventory/useInventory'
import type { Inventory } from '@/types/model/inventory'

interface Props {
  inventories: Inventory[]
  isAdmin: boolean
}

defineProps<Props>()

const emits = defineEmits(['end'])

/**
 * Formats a Unix timestamp into a localized date string.
 */
const formatDate = (data: number): string => {
  const date = new Date(data * 1000)
  return date.toLocaleString()
}

const { endInventory } = useInventory()

const end = async (id: number): Promise<void> => {
  await endInventory(id)
  emits('end')
}
</script>

<template>
  <div class="overflow-auto" v-if="inventories">
    <table class="w-full" :aria-label="$t('inventory')">
      <thead>
        <tr>
          <th scope="col" class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('started_at') }}</th>
          <th scope="col" class="border-b border-outline-low align-top p-2.5 text-left">{{ $t('ended_at') }}</th>
          <th scope="col" class="alignRight border-b border-outline-low align-top p-2.5 text-left">{{ $t('found') }}</th>
          <th scope="col" class="alignRight border-b border-outline-low align-top p-2.5 text-left">
            {{ $t('not_found') }}
          </th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="inventory in inventories" :key="inventory.id">
          <td class="border-b border-outline-low align-top p-2.5">{{ inventory.startedAt ? formatDate(inventory.startedAt) : null }}</td>
          <td class="border-b border-outline-low align-top p-2.5">
            {{ inventory.endedAt ? formatDate(inventory.endedAt) : null }}
            <BButton
              design="text"
              @click="end(inventory.id)"
              v-if="inventory.endedAt === null && isAdmin"
            >
              {{ $t('end') }}
            </BButton>
          </td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">{{ inventory.found }}</td>
          <td class="alignRight border-b border-outline-low align-top p-2.5">{{ inventory.notFound }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.alignRight {
  text-align: right;
}
</style>
