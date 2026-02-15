<template>
  <div class="container">

    <h1>Task Buddy</h1>

    <!-- Input Area -->
    <div class="input-group">
      <input 
        type="text" 
        v-model="taskText"
        placeholder="Enter a new task..."
      />
      <button class="add-btn" @click="addTask">
        Add
      </button>
    </div>

    <!-- Task List -->
    <div 
      v-for="(task, index) in tasks" 
      :key="index"
      class="task-item"
    >

      <!-- Task Text -->
      <span :class="{ completed: task.completed }">
        {{ task.text }}
      </span>

      <div class="btn-group">
        <!-- Complete Button -->
        <button 
          class="complete-btn"
          @click="toggleComplete(index)"
        >
          {{ task.completed ? "Undo" : "Complete" }}
        </button>

        <!-- Delete Button -->
        <button 
          class="delete-btn"
          @click="deleteTask(index)"
        >
          Delete
        </button>
      </div>

    </div>

  </div>
</template>

<script setup>

import { ref } from "vue"

const taskText = ref("")
const tasks = ref([])

function addTask() {
  if (taskText.value.trim() === "") return

  tasks.value.push({
    text: taskText.value,
    completed: false
  })

  taskText.value = ""
}

function deleteTask(index) {
  tasks.value.splice(index, 1)
}

function toggleComplete(index) {
  tasks.value[index].completed = !tasks.value[index].completed
}

</script>

<style>

.container {
  max-width: 450px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  padding: 8px;
}

button {
  padding: 6px 10px;
  cursor: pointer;
  border: none;
  border-radius: 4px;
}

/* Add button */
.add-btn {
  background-color: #3498db;
  color: white;
}

/* Task item */
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  margin-bottom: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

/* Group buttons */
.btn-group {
  display: flex;
  gap: 6px;
}

/* Complete button */
.complete-btn {
  background-color: #2ecc71;
  color: white;
}

/* Delete button */
.delete-btn {
  background-color: #e74c3c;
  color: white;
}

/* Completed task style */
.completed {
  text-decoration: line-through;
  color: #2ecc71;
  font-weight: bold;
}

</style>
