<script setup>
import { ref, watch, onMounted } from 'vue';

// toggle shoe/hide
const show = ref(false);
function showData() {
    show.value = !show.value
}

// Add task
const tasks = ref([]);
const newTask = ref("");

function addTask() {
    if (newTask.value != "") {
        tasks.value.push(newTask.value);
        newTask.value = "";
    }
}

// Delete Task
function deleteTask(id) {
    tasks.value.splice(id, 1);
}

// Local Storage Data Pass
onMounted(() => {
    const saveTasks = localStorage.getItem("tasks");
    if (saveTasks) {
        tasks.value = JSON.parse(saveTasks);
    }
})

watch(tasks, (newVal) => {
    localStorage.setItem('tasks', JSON.stringify(newVal))
}, { deep: true })


</script>

<template>
    <div class="flex flex-col items-center justify-center mt-20">
        <h1 class="text-bold text-5xl">Task Management App</h1>
        <h2 class="text-bold text-2xl mt-10" v-show="tasks.value === 0">No task available</h2>
        <button @click="showData"
            class="text-bold text-white text-2xl bg-gray-700 hover:bg-gray-800 p-4 rounded-2xl mt-15">Input
            Task</button>
    </div>

    <div v-show="show" class="flex flex-col items-center justify-center mt-15">
        <input type="text" v-model="newTask" class="border-2 p-4 text-2xl" placeholder="Input task here">
        <button @click="addTask" class="mt-10 bg-gray-700 hover:bg-gray-800 text-white p-4 text-2xl rounded-2xl">Add
            Task</button>
    </div>
    <div v-for="(task, index) in tasks" :key="index" class="flex items-center justify-between w-[400px] mx-auto mt-10">
        <h1 class="border-2 mt-5 p-4 bg-zinc-800 rounded-2xl text-2xl text-center text-white">{{ task }}</h1>
        <button class="text-white bg-pink-700 p-4 mt-5 border-2 text-2xl rounded-2xl"
            @click="deleteTask(id)">Delete</button>

    </div>
</template>

<style scoped></style>