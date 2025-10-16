<template>
  <div class="container">
    <h1 class="header">Задачи на день</h1>
    <div class="tasks">
      <TodoItem v-for="task in tasks" :key="task.id" :task="task" />
    </div>
  </div>
</template>

<script setup lang="ts">
  import TodoItem from './components/TodoItem.vue';

  // список задач
  const tasks = [
    {id: 1, title: "Купить продукты", isImportant: true},
    {id: 2, title: "Позвонить другу", isImportant: false},
    {id: 3, title: "Сделать уборку", isImportant: true},
    {id: 4, title: "Посмотреть фильм", isImportant: false},
    {id: 5, title: "Погулять с собакой", isImportant: true},
  ]
</script>

<style>
.container {
  max-width: 700px;
  margin: 0 auto;
  padding: 25px;
}

.header {
  font-size: 2.5em;
  color: #444;
  text-align: center;
  margin-bottom: 25px;
}

.tasks {
  display: flex;
  gap: 15px;
  flex-direction: column;
}
</style>
