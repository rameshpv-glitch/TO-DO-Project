<script setup>
import { onMounted, ref } from 'vue';

const todos = ref([]);
const newTask = ref('');

const fetchTodos = async () => {
  const res = await fetch('http://127.0.0.1:8000/api/todos');
  todos.value = await res.json();
};

const addTodo = async () => {
  if (!newTask.value.trim()) return;
  const res = await fetch('http://127.0.0.1:8000/api/todos', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({ id: Date.now(), title: newTask.value.trim(), completed: false })
  });
  const item = await res.json();
  todos.value.push(item);
  newTask.value = '';
};

const toggleTodo = async (todo) => {
  await fetch(`http://127.0.0.1:8000/api/todos/${todo.id}`, {
    method: 'PATCH',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({ completed: !todo.completed })
  });
  todo.completed = !todo.completed;
};

onMounted(fetchTodos);
</script>

<template>
  <main class="app">
    <h1>To-Do List</h1>
    <p>Basic list with tick marks to mark items complete.</p>

    <div class="row">
      <input v-model="newTask" @keyup.enter="addTodo" placeholder="Add a new task" />
      <button @click="addTodo">Add</button>
    </div>

    <ul>
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        <button class="check" @click="toggleTodo(todo)" :class="{ done: todo.completed }">
          {{ todo.completed ? '✓' : '' }}
        </button>
        <span :class="{ completed: todo.completed }">{{ todo.title }}</span>
      </li>
    </ul>
  </main>
</template>

<style scoped>
* { box-sizing: border-box; font-family: Arial, sans-serif; }
body { margin: 0; background: #f5f7fb; }
.app { max-width: 640px; margin: 40px auto; padding: 24px; background: white; border-radius: 16px; box-shadow: 0 8px 24px rgba(0,0,0,0.08); }
h1 { margin-top: 0; }
.row { display: flex; gap: 10px; margin-bottom: 16px; }
input { flex: 1; padding: 10px; border: 1px solid #cdd5df; border-radius: 8px; }
button { padding: 10px 12px; border: none; border-radius: 8px; cursor: pointer; background: #2563eb; color: white; }
ul { list-style: none; padding: 0; margin: 0; }
.todo-item { display: flex; align-items: center; gap: 10px; padding: 10px 0; border-bottom: 1px solid #eef2f7; }
.check { width: 28px; height: 28px; border-radius: 50%; border: 2px solid #2563eb; background: white; color: #2563eb; font-weight: bold; }
.check.done { background: #16a34a; border-color: #16a34a; color: white; }
.completed { text-decoration: line-through; color: #6b7280; }
</style>
