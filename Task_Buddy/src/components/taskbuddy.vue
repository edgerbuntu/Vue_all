<template>
  
  <div>

    <!-- This is the task name input -->
    <input 
     type="text" v-model="taskText"/> 

    <!-- This button -->
    <button @click="addTask"> Add Task </button>

    <!-- This will show all tasks -->
    <div v-for="(task, index) in tasks" :key="index">
      
      <!-- Display the task text -->
      {{ task }}

      <!-- Delete button for each task -->
      <button @click="deleteTask(index)"> Delete </button>

    </div>

  </div>
</template>

<script setup>

import { ref } from "vue"

const taskText = ref("")

const tasks = ref([])

function addTask() {
  // If input is empty, do nothing
  if (taskText.value === "") return

  // Push the input text into the tasks array
  tasks.value.push(taskText.value)

  // Clear the input field
  taskText.value = ""
}

// Function to delete a task
function deleteTask(index) {

  tasks.value.splice(index, 1)

}

</script>
