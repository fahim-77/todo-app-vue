<script lang="ts" setup>
import { computed, provide, reactive, ref } from 'vue'
import AddTask from './AddTask.vue'
import type { TaskDetailType } from './type'
import TaskCard from './TaskCard.vue'
const taskList = reactive<TaskDetailType[]>([])

function addTaskToList(newTask: TaskDetailType) {
  const ok = { ...newTask, id: Date.now() }
  taskList.push(ok)
}

function removeHandler(id: string) {
  const index = taskList.findIndex((t) => t.id === id)
  if (index !== -1) {
    taskList.splice(index, 1)
    console.log('Task removed:', id)
  } else {
    console.warn('Task not found with id:', id)
  }
}

function changeStatus(id: string, status: number) {
  console.log('fahimmmmmmmmmmmmmmmmmmmmmmmmmm')
  const task = taskList.find((t) => t.id === id)
  if (task) {
    task.status = status
    console.log('Updated task:', task)
  } else {
    console.warn('Task not found with id:', id)
  }
}
provide('changeStatus', changeStatus)
provide('removeHandler', removeHandler)

const todoTasks = computed(() => taskList.filter((t) => t.status === 0))
const doingTasks = computed(() => taskList.filter((t) => t.status === 1))
const incompleteTasks = computed(() => taskList.filter((t) => t.status === 2))
const doneTasks = computed(() => taskList.filter((t) => t.status === 3))
console.log(',,,,,,,,,,,,,fffffffffffffffffffffff,,,', todoTasks)
</script>
<template>
  <div class="w-full h-screen flex justify-center items-center">
    <div class="w-2/3 h-[80vh] flex flex-col">
      <div class="w-full h-full grid grid-cols-4 grid-flow-row gap-x-4 items-start">
        <div class="flex flex-col gap-2 h-full">
          <div class="py-2 h-10 bg-gradient-to-r from-pink-500 to-pink-200 rounded-lg">
            <h2 class="text-center">برای انجام</h2>
          </div>
          <div
            class="w-full h-full rounded-lg border border-pink-200 flex flex-col px-1 py-2 overflow-y-auto"
          >
            <TaskCard
              v-for="(task, index) in todoTasks"
              v-bind:task="task"
              v-bind:key="index"
              v-bind:bgClass="'bg-pink-200/20'"
            />

            <AddTask v-on:addTaskToList="addTaskToList" />
          </div>
        </div>
        <div class="flex flex-col gap-2 h-full">
          <div class="py-2 h-10 bg-gradient-to-r from-blue-500 to-blue-200 rounded-lg">
            <h2 class="text-center">در حال انجام</h2>
          </div>
          <div class="w-full h-full rounded-lg border border-blue-200 flex flex-col px-1 py-2">
            <TaskCard
              v-for="(task, index) in doingTasks"
              v-bind:task="task"
              v-bind:key="index"
              v-bind:bgClass="'bg-blue-200/20'"
            />
          </div>
        </div>
        <div class="flex flex-col gap-2 h-full">
          <div class="py-2 h-10 bg-gradient-to-r from-yellow-500 to-yellow-200 rounded-lg">
            <h2 class="text-center">ناقص</h2>
          </div>
          <div class="w-full h-full rounded-lg border border-yellow-200 flex flex-col px-1 py-2">
            <TaskCard
              v-for="(task, index) in incompleteTasks"
              v-bind:task="task"
              v-bind:key="index"
              v-bind:bgClass="'bg-yellow-200/20'"
            />
          </div>
        </div>
        <div class="flex flex-col gap-2 h-full">
          <div class="py-2 h-10 bg-gradient-to-r from-green-500 to-green-200 rounded-lg">
            <h2 class="text-center">تکمیل شده</h2>
          </div>
          <div
            class="w-full h-full rounded-lg border border-green-200 flex flex-col gap-2 px-1 py-2"
          >
            <TaskCard
              v-for="(task, index) in doneTasks"
              v-bind:task="task"
              v-bind:key="index"
              v-bind:bgClass="'bg-green-200/20'"
            />
          </div>
        </div>

        <!-- <div>
          <input type="text" placeholder="کار مورد نظر خود را اضافه نمایید ..." />
          <Icon icon="ph:coffee" class="text-pink-500 size-20" />
          <Icon icon="streamline-stickies-color:love" width="40" height="40" />
        </div> -->
      </div>
    </div>
  </div>
</template>
