<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import ListItem from './ListItem.vue'

type TodoItem = {
  id: number
  title: string
  checked: boolean
}

const STORAGE_KEY = 'vue-todo-list-quinten'

const newTask = ref('')
const editingId = ref<number | null>(null)

const listItems = ref<TodoItem[]>([
  { id: 1, title: 'Make a todo list app', checked: true },
  { id: 2, title: 'Predict the weather', checked: false },
  { id: 3, title: 'Play some tunes', checked: false },
  { id: 4, title: "Let's get cooking", checked: false },
  { id: 5, title: 'Pump some iron', checked: false },
  { id: 6, title: 'Track my expenses', checked: false },
  { id: 7, title: 'Organize a game night', checked: false },
  { id: 8, title: 'Learn a new language', checked: false },
  { id: 9, title: 'Publish my work', checked: false }
])

const sortedList = computed(() => {
  return [...listItems.value].sort((a, b) => Number(a.checked) - Number(b.checked))
})

const pendingTasks = computed(() => {
  return listItems.value.filter((item) => !item.checked).length
})

const completedTasks = computed(() => {
  return listItems.value.filter((item) => item.checked).length
})

const saveInLocalStorage = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(listItems.value))
}

const loadFromLocalStorage = () => {
  const savedItems = localStorage.getItem(STORAGE_KEY)

  if (savedItems) {
    listItems.value = JSON.parse(savedItems)
  }
}

const addOrUpdateTask = () => {
  const title = newTask.value.trim()

  if (!title) {
    alert('Escribe una tarea antes de guardar.')
    return
  }

  if (editingId.value !== null) {
    const task = listItems.value.find((item) => item.id === editingId.value)

    if (task) {
      task.title = title
    }

    editingId.value = null
    newTask.value = ''
    return
  }

  const newItem: TodoItem = {
    id: Date.now(),
    title,
    checked: false
  }

  listItems.value.push(newItem)
  newTask.value = ''
}

const toggleTask = (id: number) => {
  const task = listItems.value.find((item) => item.id === id)

  if (task) {
    task.checked = !task.checked
  }
}

const editTask = (id: number) => {
  const task = listItems.value.find((item) => item.id === id)

  if (task) {
    editingId.value = task.id
    newTask.value = task.title
  }
}

const deleteTask = (id: number) => {
  const confirmDelete = confirm('¿Seguro que deseas eliminar esta tarea?')

  if (confirmDelete) {
    listItems.value = listItems.value.filter((item) => item.id !== id)
  }
}

const cancelEdit = () => {
  editingId.value = null
  newTask.value = ''
}

onMounted(() => {
  loadFromLocalStorage()
})

watch(
  listItems,
  () => {
    saveInLocalStorage()
  },
  { deep: true }
)
</script>

<template>
  <section class="todo-card">
    <form class="form" @submit.prevent="addOrUpdateTask">
      <input
        v-model="newTask"
        type="text"
        placeholder="Escribe una nueva tarea..."
      />

      <button type="submit">
        {{ editingId === null ? 'Agregar' : 'Actualizar' }}
      </button>

      <button
        v-if="editingId !== null"
        type="button"
        class="cancel"
        @click="cancelEdit"
      >
        Cancelar
      </button>
    </form>

    <div class="summary">
      <span>Pendientes: {{ pendingTasks }}</span>
      <span>Completadas: {{ completedTasks }}</span>
      <span>Total: {{ listItems.length }}</span>
    </div>

    <ul class="todo-list">
      <ListItem
        v-for="item in sortedList"
        :key="item.id"
        :id="item.id"
        :title="item.title"
        :is-checked="item.checked"
        @toggle="toggleTask"
        @edit="editTask"
        @delete="deleteTask"
      />
    </ul>
  </section>
</template>

<style scoped>
.todo-card {
  background: #f8fafc;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 12px 30px rgba(15, 23, 42, 0.1);
}

.form {
  display: flex;
  gap: 10px;
  margin-bottom: 18px;
}

input {
  flex: 1;
  padding: 13px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
  font-size: 1rem;
}

button {
  border: none;
  padding: 12px 16px;
  border-radius: 12px;
  background: #2563eb;
  color: #ffffff;
  font-weight: 700;
  cursor: pointer;
}

.cancel {
  background: #64748b;
}

.summary {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 18px;
}

.summary span {
  background: #e2e8f0;
  color: #334155;
  padding: 8px 12px;
  border-radius: 999px;
  font-weight: 700;
}

.todo-list {
  padding: 0;
  margin: 0;
  list-style: none;
}

@media (max-width: 600px) {
  .form {
    flex-direction: column;
  }
}
</style>