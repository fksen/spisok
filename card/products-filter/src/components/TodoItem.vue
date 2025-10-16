<template>
  <div class="task" :class="{ 'task-urgent': task.isImportant }">
    <h3 class="task-name">{{ task.title }}</h3>
    <span v-if="task.isImportant" class="task-mark">!</span>
  </div>
</template>

<script setup lang="ts">
interface Task {
  id: number;
  title: string;
  isImportant?: boolean;
}

defineProps<{
  task: Task;
}>();
</script>

<style scoped>
.task {
  padding: 20px;
  border: 2px solid #32cd32;
  background: #fffacd;
  border-radius: 8px;
}

.task-urgent {
  border: 3px solid #ff6347;
  background: #ffe4b5;
}

.task-name {
  margin: 0;
  font-size: 20px;
  color: #333;
  font-weight: 700;
  display: inline-block;
}

.task-mark {
  display: inline-block;
  padding: 6px 12px;
  background: #ff6347;
  color: #fff;
  border-radius: 15px;
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  float: right;
}
</style>
