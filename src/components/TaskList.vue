<template>
  <div class="card shadow-sm border-0">
    <div class="table-responsive">
      <table class="table table-hover align-middle mb-0">
        <thead class="table-dark">
          <tr>
            <th class="ps-4" style="width: 15%">Time</th>
            <th style="width: 45%">Task Details</th>
            <th style="width: 20%">Status</th>
            <th class="text-end pe-4" style="width: 20%">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="task in tasks" :key="task.id">
            <td class="ps-4 fw-bold text-primary">{{ task.time }}</td>
            
            <td>
              <div class="fw-semibold text-dark">{{ task.content }}</div>
              <span v-if="task.frequency === 'daily'" class="badge bg-warning text-dark small-badge">Daily Routine</span>
              <span v-else class="badge bg-danger small-badge">One-time Task</span>
            </td>

            <td>
              <select 
                :value="task.status" 
                @change="$emit('status-change', task.id, $event.target.value)"
                class="form-select form-select-sm"
                :class="statusColor(task.status)"
              >
                <option value="Pending">Pending</option>
                <option value="Completed">Completed</option>
                <option value="Missed">Missed</option>
              </select>
            </td>

            <td class="text-end pe-4">
              <div class="btn-group">
                <button 
                  v-if="task.status === 'Completed'" 
                  @click="showPhoto = true" 
                  class="btn btn-sm btn-outline-info" 
                  title="View Evidence"
                >
                  📷
                </button>
                <button @click="$emit('edit-task', task)" class="btn btn-sm btn-light border" title="Edit">
                  ✏️
                </button>
                <button @click="$emit('delete-task', task.id)" class="btn btn-sm btn-light border text-danger" title="Delete">
                  🗑️
                </button>
              </div>
            </td>
          </tr>
          
          <tr v-if="tasks.length === 0">
            <td colspan="4" class="text-center py-5 text-muted">No tasks scheduled for this day.</td>
          </tr>
        </tbody>
      </table>
    </div>

    <div v-if="showPhoto" class="modal-overlay" @click="showPhoto = false">
      <div class="modal-content" @click.stop>
        <div class="d-flex justify-content-between align-items-center mb-3">
          <h5 class="mb-0">AR Evidence Photo</h5>
          <button class="btn-close" @click="showPhoto = false"></button>
        </div>
        <img src="/public/evidence.jpg" class="img-fluid rounded shadow" alt="Evidence">
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
defineProps(['tasks']);
defineEmits(['delete-task', 'edit-task', 'status-change']);

const showPhoto = ref(false);

const statusColor = (status) => {
  if (status === 'Completed') return 'text-success border-success fw-bold';
  if (status === 'Missed') return 'text-danger border-danger fw-bold';
  return 'text-primary border-primary';
};
</script>

<style scoped>
.small-badge {
  font-size: 0.65rem;
  padding: 0.25em 0.5em;
  margin-top: 4px;
  display: inline-block;
}


.btn-group .btn {
  padding-left: 0.5rem;
  padding-right: 0.5rem;
}


.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}
.modal-content {
  background: white;
  padding: 20px;
  border-radius: 12px;
  max-width: 500px;
  width: 90%;
  position: relative;
}
</style>