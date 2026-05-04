<template>
  <div class="card shadow-sm border-0 bg-light">
    <div class="card-body">
      <h5 class="card-title mb-4">{{ editingTask ? 'Edit Task' : 'New Task' }}</h5>
      <form @submit.prevent="submitForm">
        <div class="mb-3">
          <label class="form-label fw-semibold small">Task Description</label>
          <input v-model="form.content" type="text" class="form-control" placeholder="e.g., Insulin Injection" required>
        </div>
        
        <div class="mb-3">
          <label class="form-label fw-semibold small">Time</label>
          <input v-model="form.time" type="time" class="form-control" required>
        </div>

        <div class="mb-4">
          <label class="form-label fw-semibold small">Frequency</label>
          <div class="btn-group w-100" role="group">
            <input type="radio" class="btn-check" v-model="form.frequency" value="once" id="once">
            <label class="btn btn-outline-secondary btn-sm" for="once">One-time</label>
            
            <input type="radio" class="btn-check" v-model="form.frequency" value="daily" id="daily">
            <label class="btn btn-outline-secondary btn-sm" for="daily">Daily Task</label>
          </div>
        </div>

        <button type="submit" class="btn w-100 py-2" :class="editingTask ? 'btn-warning' : 'btn-primary'">
          {{ editingTask ? 'Update Task' : 'Add to Schedule' }}
        </button>
        
        <button v-if="editingTask" @click="cancelEdit" type="button" class="btn btn-link w-100 mt-2 text-secondary text-decoration-none">Cancel</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps(['editingTask', 'selectedDate']);
const emit = defineEmits(['add-task', 'update-task']);

// 1. 先定义表单初始状态
const form = ref({ 
  content: '', 
  time: '', 
  frequency: 'once',
  date: props.selectedDate
});

// 2. 先定义重置函数 (提升位置，防止 watch 调用时找不到)
const resetForm = () => {
  form.value = { 
    content: '', 
    time: '', 
    frequency: 'once', 
    date: props.selectedDate 
  };
};

// 3. 监听编辑状态
watch(() => props.editingTask, (newVal) => {
  if (newVal) {
    form.value = { ...newVal };
  } else {
    resetForm();
  }
}, { immediate: true });

// 4. 监听日期切换
watch(() => props.selectedDate, (newDate) => {
  if (!props.editingTask) {
    form.value.date = newDate;
  }
});

// 5. 其他逻辑函数
const submitForm = () => {
  if (props.editingTask) {
    emit('update-task', { ...form.value });
  } else {
    emit('add-task', { ...form.value, date: props.selectedDate });
  }
  resetForm();
};

const cancelEdit = () => {
  emit('update-task', null);
  resetForm();
};
</script>