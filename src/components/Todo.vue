<script setup lang="ts">
import type { Todo } from '../types';


const props = defineProps<{
    todo: Todo
}>()

const emit = defineEmits<{
    toggle : [todoId: number]
    delete: [todoId: number]
}>()

function handleClick (){
    emit('toggle', props.todo.id)
}

function handleDelete() {
    emit('delete', props.todo.id)
}

</script>

<template>

<div @click="handleClick">

    <p :style="{ textDecoration: todo.completed ? 'line-through' : 'none' }">
        {{ todo.title }}
    </p>
    <button @click.stop="handleDelete">Delete</button>


</div>


</template>

<style scoped></style>
