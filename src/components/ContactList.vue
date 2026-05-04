<script setup>
defineProps({
  contacts: {
    type: Array,
    required: true
  },
  selectedContactId: {
    type: [Number, null],
    default: null
  }
})

defineEmits(['select-contact', 'add-contact'])
</script>

<template>
  <div class="left-panel">
    <h2>All Contacts</h2>
    <div class="contacts-list">
      <div
        v-for="contact in contacts"
        :key="contact.id"
        class="contact-item"
        :class="{ selected: contact.id === selectedContactId }"
        @click="$emit('select-contact', contact)"
      >
        {{ contact.name }}
      </div>
    </div>
    <button class="btn btn-add" @click="$emit('add-contact')">Add</button>
  </div>
</template>

<style scoped>
.left-panel {
  width: 35%;
  border-right: 2px solid #333;
  padding: 16px;
  display: flex;
  flex-direction: column;
  background-color: #2d2d2d;
}

.left-panel h2 {
  margin: 0 0 12px 0;
  font-size: 16px;
  color: #e0e0e0;
}

.contacts-list {
  flex: 1;
  overflow-y: auto;
  border: 1px solid #444;
  border-radius: 4px;
  margin-bottom: 12px;
  background-color: #2d2d2d;
}

.contact-item {
  padding: 10px 12px;
  border-bottom: 1px solid #3a3a3a;
  cursor: pointer;
  transition: background-color 0.2s;
  color: #e0e0e0;
}

.contact-item:hover {
  background-color: #383838;
}

.contact-item.selected {
  background-color: #0078d4;
  color: white;
}

.contact-item:last-child {
  border-bottom: none;
}

.btn {
  padding: 8px 16px;
  border: 1px solid #444;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.btn-add {
  align-self: center;
  background-color: #3a3a3a;
  color: #e0e0e0;
}

.btn-add:hover {
  background-color: #454545;
}
</style>
