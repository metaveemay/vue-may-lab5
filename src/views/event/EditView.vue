<script setup lang="ts">
import { toRefs } from 'vue'
import { useRouter } from 'vue-router'
import type { Event } from '@/types'
import { useMessageStore } from '@/stores/message'

const props = defineProps<{
  event: Event
}>()
const { event } = toRefs(props)

const router = useRouter()
const store = useMessageStore()
const saveEdit = () => {
  store.updateMessage(`The event "${event.value.title}" has been updated successfully!`)
  setTimeout(() => {
    store.resetMessage()
  }, 3000)
  router.push({ name: 'event-detail-view', params: { id: props.event.id } })
}
</script>

<template>
  <p>Edit event here</p>
  <button @click="saveEdit">Save Edit</button>
</template>