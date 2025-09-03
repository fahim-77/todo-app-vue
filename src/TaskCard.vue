<script setup lang="ts">
import type { TaskDetailType } from './type'

const props = defineProps<{ task: TaskDetailType }>()
console.log('ffffffffffffffffff', props.task)
</script>

<template>
  <div class="w-full rounded-lg border border-gray-100">
    <h3>{{ props.task.title }}</h3>
    <div>
      <label for="">در حال انجام</label>
      <input type="radio" />
    </div>
    <div>
      <label for="">ناقص</label>
      <input type="radio" />
    </div>
    <div>
      <label for="">انجام شده</label>
      <input type="radio" />
    </div>
  </div>
</template>
