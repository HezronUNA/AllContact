<script setup>
import { ref } from 'vue'
import ContactList from './components/ContactList.vue'
import ContactForm from './components/ContactForm.vue'

const contacts = ref([
  { id: 1, name: 'Gonzalo Gonzalez', work: 'Developer', mobile: '123456789', email: 'gonzalo@example.com', address: 'Calle 1' },
  { id: 2, name: 'Mario Maroto', work: 'Designer', mobile: '987654321', email: 'mario@example.com', address: 'Calle 2' },
  { id: 3, name: 'Rodrigo Rodriguez', work: 'Manager', mobile: '555555555', email: 'rodrigo@example.com', address: 'Calle 3' },
  { id: 4, name: 'Zara Soto', work: 'Analyst', mobile: '777777777', email: 'zara@example.com', address: 'Calle 4' }
])

const selectedContactId = ref(null)
const formData = ref({
  name: '',
  work: '',
  mobile: '',
  email: '',
  address: ''
})

const selectContact = (contact) => {
  selectedContactId.value = contact.id
  formData.value = { ...contact }
}

const handleAddContact = () => {
  selectedContactId.value = null
  formData.value = {
    name: '',
    work: '',
    mobile: '',
    email: '',
    address: ''
  }
}

const handleSaveContact = () => {
  if (!formData.value.name.trim()) {
    alert('El nombre es requerido')
    return
  }

  if (selectedContactId.value === null) {
    // Nuevo contacto
    const newContact = {
      id: Math.max(...contacts.value.map(c => c.id), 0) + 1,
      ...formData.value
    }
    contacts.value.push(newContact)
    selectedContactId.value = newContact.id
  } else {
    // Actualizar contacto existente
    const index = contacts.value.findIndex(c => c.id === selectedContactId.value)
    if (index !== -1) {
      contacts.value[index] = { id: selectedContactId.value, ...formData.value }
    }
  }
}

const handleDeleteContact = () => {
  if (selectedContactId.value === null) {
    alert('Selecciona un contacto para eliminar')
    return
  }

  contacts.value = contacts.value.filter(c => c.id !== selectedContactId.value)
  selectedContactId.value = null
  formData.value = {
    name: '',
    work: '',
    mobile: '',
    email: '',
    address: ''
  }
}

const updateFormField = (field, value) => {
  formData.value[field] = value
}
</script>

<template>
  <div class="app-container">
    <div class="window-header">Contact Manager</div>
    
    <div class="window-content">
      <ContactList
        :contacts="contacts"
        :selected-contact-id="selectedContactId"
        @select-contact="selectContact"
        @add-contact="handleAddContact"
      />

      <ContactForm
        :form-data="formData"
        @update:name="updateFormField('name', $event)"
        @update:work="updateFormField('work', $event)"
        @update:mobile="updateFormField('mobile', $event)"
        @update:email="updateFormField('email', $event)"
        @update:address="updateFormField('address', $event)"
        @save="handleSaveContact"
        @delete="handleDeleteContact"
      />
    </div>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 900px;
  margin: 40px auto;
  border: 2px solid #444;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.5);
  background-color: #1e1e1e;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #e0e0e0;
}

.window-header {
  background-color: #0078d4;
  color: white;
  padding: 12px 16px;
  font-weight: bold;
  font-size: 14px;
}

.window-content {
  display: flex;
  height: 500px;
}
</style>
