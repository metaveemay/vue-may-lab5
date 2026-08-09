<script setup lang="ts">
import EventCard from '@/components/EventCard.vue'
import type { Event } from '@/types'
import { ref, watchEffect, computed } from 'vue'
import EventService from '@/services/EventService'
import { useRouter } from 'vue-router' // <-- 1. นำเข้า useRouter

const events = ref<Event[] | null>(null)
const totalEvents = ref(0) 

const props = defineProps({
  page: {
    type: Number,
    required: true
  },
  size: {
    type: Number,
    required: true
  }
})

const page = computed(() => props.page)
const router = useRouter() // <-- 2. ประกาศตัวแปร router

const hasNextPage = computed(() => {
  // เปลี่ยนจากหาร 2 เป็นหาร props.size
  const totalPages = Math.ceil(totalEvents.value / props.size)
  return page.value < totalPages
})

watchEffect(() => {
  // เปลี่ยนจากเลข 2 เป็น props.size
  EventService.getEvents(props.size, page.value)
    .then((response) => {
      events.value = response.data
      totalEvents.value = response.headers['x-total-count']
    })
    .catch((error) => {
      console.error('There was an error!', error)
      // <-- 3. สั่งให้เด้งไปหน้า Error ทันทีที่เน็ตหลุดหรือโหลดข้อมูลพัง
      router.push({ name: 'network-error-view' }) 
    })
})
</script>

<template>
  <h1>Events For Good</h1>
  <div class="flex flex-col items-center">
    <!-- โชว์การ์ดอีเวนต์ -->
    <EventCard v-for="event in events" :key="event.id" :event="event" />
    
    <!-- ปุ่มเปลี่ยนหน้า -->
    <div class="flex w-[290px]">
      <RouterLink
        class="flex-1 no-underline text-gray-700 text-left"
        id="page-prev"
        :to="{ name: 'event-list-view', query: { page: page - 1, size: props.size } }"
        rel="prev"
        v-if="page != 1"
      >
        &#60; Prev Page
      </RouterLink>

      <RouterLink
        class="flex-1 no-underline text-gray-700 text-right"
        id="page-next"
        :to="{ name: 'event-list-view', query: { page: page + 1, size: props.size } }"
        rel="next"
        v-if="hasNextPage"
      >
        Next Page &#62;
      </RouterLink>
      
    </div>
  </div>
</template>

</style>