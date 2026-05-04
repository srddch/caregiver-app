<template>
  <div class="container py-5">
    <header class="mb-4 text-center">
      <h1 class="display-6 fw-bold text-primary">Caregiver Task Manager</h1>
      <p class="text-secondary">Weekly Care Routine & Scheduling</p>
    </header>

    <div class="d-flex justify-content-center mb-4 gap-2 flex-wrap">
      <button 
        v-for="day in weekDates" 
        :key="day.fullDate"
        @click="selectedDate = day.fullDate"
        class="btn shadow-sm date-btn"
        :class="selectedDate === day.fullDate ? 'btn-primary' : 'btn-outline-primary'"
      >
        <div class="small">{{ day.weekday }}</div>
        <div class="fw-bold">{{ day.displayDate }}</div>
      </button>
    </div>

    <div class="row g-4">
      <div class="col-lg-4">
        <TaskForm 
          :selectedDate="selectedDate"
          :editingTask="currentTask"
          @add-task="handleAddTask" 
          @update-task="handleUpdateTask"
        />
      </div>

      <div class="col-lg-8">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h4 class="mb-0 text-dark">Tasks for {{ selectedDate }}</h4>
          <div>
            <span class="badge bg-light text-dark border me-1">Status Priority</span>
            <span class="badge bg-light text-dark border">Time Order</span>
          </div>
        </div>
        <TaskList 
          :tasks="filteredAndSortedTasks" 
          @delete-task="handleDeleteTask"
          @edit-task="setEditTask"
          @status-change="handleStatusChange"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import TaskForm from './components/TaskForm.vue';
import TaskList from './components/TaskList.vue';

const tasks = ref([]);
const currentTask = ref(null);
const selectedDate = ref(new Date().toISOString().split('T')[0]);

const weekDates = computed(() => {
  const dates = [];
  const now = new Date();
  const startOfWeek = new Date(now.setDate(now.getDate() - now.getDay() + 1));

  for (let i = 0; i < 7; i++) {
    const d = new Date(startOfWeek);
    d.setDate(d.getDate() + i);
    const fullDate = d.toISOString().split('T')[0];
    dates.push({
      fullDate,
      displayDate: d.getDate() + '/' + (d.getMonth() + 1),
      weekday: d.toLocaleDateString('en-US', { weekday: 'short' })
    });
  }
  return dates;
});

const filteredAndSortedTasks = computed(() => {
  const statusWeight = { 'Pending': 1, 'Missed': 2, 'Completed': 3 };

  return tasks.value
    .filter(task => task.date === selectedDate.value || task.frequency === 'daily')
    .sort((a, b) => {
      const weightA = statusWeight[a.status] || 99;
      const weightB = statusWeight[b.status] || 99;
      if (weightA !== weightB) return weightA - weightB;
      return a.time.localeCompare(b.time);
    });
});

const fetchTasks = () => {
  const saved = localStorage.getItem('care_tasks_v2');
  tasks.value = saved ? JSON.parse(saved) : [];
};

const handleAddTask = (newTask) => {
  tasks.value.push({ ...newTask, id: Date.now(), status: 'Pending' });
  syncData();
};

const handleUpdateTask = (updatedTask) => {
  const index = tasks.value.findIndex(t => t.id === updatedTask.id);
  if (index !== -1) tasks.value[index] = updatedTask;
  currentTask.value = null;
  syncData();
};

const handleDeleteTask = (id) => {
  if (confirm('Delete this task?')) {
    tasks.value = tasks.value.filter(t => t.id !== id);
    syncData();
  }
};

const handleStatusChange = (id, newStatus) => {
  const task = tasks.value.find(t => t.id === id);
  if (task) task.status = newStatus;
  syncData();
};

const syncData = () => {
  localStorage.setItem('care_tasks_v2', JSON.stringify(tasks.value));
};

const setEditTask = (task) => {
  currentTask.value = { ...task };
};

onMounted(fetchTasks);
</script>

<style scoped>
.date-btn {
  min-width: 80px;
}
</style>