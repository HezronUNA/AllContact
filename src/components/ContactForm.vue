<script setup>
defineProps({
  formData: {
    type: Object,
    required: true
  }
})

defineEmits(['update:name', 'update:work', 'update:mobile', 'update:email', 'update:address', 'save', 'delete'])
</script>

<template>
  <div class="right-panel">
    <div class="form-group">
      <label>name</label>
      <input
        :value="formData.name"
        type="text"
        placeholder="Enter name"
        @input="$emit('update:name', $event.target.value)"
      />
    </div>

    <div class="form-group">
      <label>work</label>
      <input
        :value="formData.work"
        type="text"
        placeholder="Enter work"
        @input="$emit('update:work', $event.target.value)"
      />
    </div>

    <div class="form-group">
      <label>mobile</label>
      <input
        :value="formData.mobile"
        type="text"
        placeholder="Enter mobile"
        @input="$emit('update:mobile', $event.target.value)"
      />
    </div>

    <div class="form-group">
      <label>email</label>
      <input
        :value="formData.email"
        type="text"
        placeholder="Enter email"
        @input="$emit('update:email', $event.target.value)"
      />
    </div>

    <div class="form-group">
      <label>address</label>
      <textarea
        :value="formData.address"
        placeholder="Enter address"
        @input="$emit('update:address', $event.target.value)"
      ></textarea>
    </div>

    <div class="button-group">
      <button class="btn btn-delete" @click="$emit('delete')">Delete</button>
      <button class="btn btn-save" @click="$emit('save')">Save</button>
    </div>
  </div>
</template>

<style scoped>
.right-panel {
  width: 65%;
  padding: 16px;
  display: flex;
  flex-direction: column;
  background-color: #252525;
}

.form-group {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}

.form-group label {
  width: 80px;
  font-weight: 500;
  color: #e0e0e0;
  font-size: 14px;
}

.form-group input,
.form-group textarea {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #444;
  border-radius: 4px;
  font-family: inherit;
  font-size: 14px;
  background-color: #3a3a3a;
  color: #e0e0e0;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #0078d4;
  box-shadow: 0 0 0 3px rgba(0, 120, 212, 0.2);
}

.form-group textarea {
  resize: vertical;
  min-height: 60px;
}

.button-group {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  margin-top: auto;
}

.btn {
  padding: 8px 16px;
  border: 1px solid #444;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.btn-delete {
  background-color: #f44336;
  color: white;
  border-color: #d32f2f;
}

.btn-delete:hover {
  background-color: #d32f2f;
}

.btn-save {
  background-color: #4caf50;
  color: white;
  border-color: #388e3c;
}

.btn-save:hover {
  background-color: #388e3c;
}
</style>
