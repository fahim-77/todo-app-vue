<script lang="ts" setup>
import { Icon } from '@iconify/vue'
import { inject, ref } from 'vue'
import type { TaskDetailType } from './type'
const isOpen = ref(false)
const emit = defineEmits(['addTaskToList'])
const taskDetail = inject<TaskDetailType>('taskDetail')!

function clickHandler() {
  emit('addTaskToList')
  isOpen.value = false
}
</script>

<template>
  <div class="w-full mt-auto">
    <div v-if="isOpen" class="w-full bg-orange-200 p-2 flex flex-col gap-2">
      <input
        type="text"
        v-model="taskDetail.title"
        placeholder="عنوان تسک"
        class="w-full outline-none border border-gray-100 rounded-lg px-4 py-1"
      />
      <textarea
        placeholder="توضیحات تسک"
        v-model="taskDetail.description"
        class="w-full outline-none border border-gray-100 rounded-lg px-4 py-1"
      ></textarea>
      <button @click="clickHandler" class="w-full rounded-lg bg-orange-500 py-2 px-4">
        افزودن
      </button>
    </div>
    <button
      v-else
      @click="isOpen = true"
      class="w-full bg-gray-500 rounded-lg py-2 px-2 mt-auto flex items-center justify-between"
    >
      <span>افزودن تسک جدید</span>
      <Icon icon="fluent-color:add-starburst-24" width="24" height="24" />
    </button>
  </div>
</template>
