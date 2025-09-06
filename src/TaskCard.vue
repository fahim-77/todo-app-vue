<script setup lang="ts">
import { Icon } from '@iconify/vue'
import type { TaskDetailType } from './type'
import { inject, ref, watch } from 'vue'

const props = defineProps<{ task: TaskDetailType; bgClass: string }>()
const selectedStatus = ref<number>(props.task.status)
const showDes = ref<boolean>(false)
const changeStatus = inject<(id: string, status: number) => void>('changeStatus')!
const removeHandler = inject<(id: string) => void>('removeHandler')!

console.log('ffffffffffffffffff', props.task)
watch(selectedStatus, () => {
  console.log('first', selectedStatus.value)
})
</script>

<template>
  <div
    :class="[
      props.bgClass,
      'w-full rounded-lg border border-gray-100 flex justify-between items-start px-4 py-2',
    ]"
  >
    <div class="flex flex-col gap-4">
      <div class="flex flex-col gap-2">
        <h3>{{ props.task.title }}</h3>
        <p v-if="showDes" class="text-sm text-gray-500">{{ props.task.description }}</p>
      </div>
      <div class="flex flex-col gap-1">
        <div class="flex items-center gap-1 text-sm">
          <input
            type="radio"
            name="status"
            :value="0"
            :checked="selectedStatus === 0"
            @change="changeStatus(props.task.id, 0)"
          />
          <label for="">برای انجام</label>
        </div>
        <div class="flex items-center gap-1 text-sm">
          <input
            type="radio"
            name="status"
            :value="1"
            :checked="selectedStatus === 1"
            @change="changeStatus(props.task.id, 1)"
          />
          <label for="">در حال انجام</label>
        </div>
        <div class="flex items-center gap-1 text-sm">
          <input
            type="radio"
            name="status"
            :value="2"
            :checked="selectedStatus === 2"
            @change="changeStatus(props.task.id, 2)"
          />
          <label for="">ناقص</label>
        </div>
        <div class="flex items-center gap-1 text-sm">
          <input
            type="radio"
            name="status"
            :value="3"
            :checked="selectedStatus === 3"
            @change="changeStatus(props.task.id, 3)"
          />
          <label for="">انجام شده</label>
        </div>
      </div>
    </div>

    <div class="flex items-center">
      <button @click="removeHandler(props.task.id)">
        <Icon icon="fluent-color:dismiss-circle-48" width="48" height="48" class="size-7" />
      </button>
      <button @click="showDes = !showDes">
        <Icon icon="fluent-color:error-circle-24" width="24" height="24" class="size-7" />
      </button>
    </div>
  </div>
</template>
