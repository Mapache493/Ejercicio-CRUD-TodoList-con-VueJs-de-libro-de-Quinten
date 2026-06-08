<script setup lang="ts">
defineProps<{
  id: number
  title: string
  isChecked: boolean
}>()

defineEmits<{
  toggle: [id: number]
  edit: [id: number]
  delete: [id: number]
}>()
</script>

<template>
  <li class="item" :class="{ completed: isChecked }">
    <label class="item-info">
      <input type="checkbox" :checked="isChecked" @change="$emit('toggle', id)" />
      <span>{{ title }}</span>
    </label>

    <div class="actions">
      <button class="edit" @click="$emit('edit', id)">Editar</button>
      <button class="delete" @click="$emit('delete', id)">Eliminar</button>
    </div>
  </li>
</template>

<style scoped>
.item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  background: #ffffff;
  padding: 14px 16px;
  margin-bottom: 12px;
  border-radius: 14px;
  box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
}

.item-info {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  color: #1e293b;
  font-weight: 600;
}

.completed span {
  text-decoration: line-through;
  color: #94a3b8;
}

.actions {
  display: flex;
  gap: 8px;
}

button {
  border: none;
  padding: 8px 12px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 700;
}

.edit {
  background: #facc15;
  color: #422006;
}

.delete {
  background: #ef4444;
  color: #ffffff;
}

@media (max-width: 600px) {
  .item {
    flex-direction: column;
    align-items: stretch;
  }

  .actions {
    justify-content: flex-end;
  }
}
</style>