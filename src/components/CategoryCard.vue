<script setup lang="ts">
import type { Event } from '@/types'

defineProps<{
  event: Event
}>()
</script>

<template>
  <div class="category-card">
    <p>Category: {{ event.category }}</p>
    <p>Organizer: {{ event.organizer }}</p>
  </div>
</template>

<style scoped>
.category-card {
  padding: 20px; /* 1. แก้จาก 10px เป็น 20px ให้กล่องใหญ่เท่า EventCard */
  width: 250px;
  cursor: pointer;
  border: 1px dotted #39495c;
  margin-bottom: 18px;
  text-align: center; /* 2. แก้จาก right เป็น center ให้ตัวหนังสืออยู่ตรงกลาง */
}
.category-card:hover {
  transform: scale(1.01);
  box-shadow: 0 3px 12px 0 rgba(0, 0, 0, 0.2);
}
</style>