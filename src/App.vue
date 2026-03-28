<script setup lang="ts">
import { computed, ref } from 'vue';
import TodoComponent from './components/Todo.vue'
import type {Todo} from './types';
const todos = ref<Todo[]>([])
const todoTitle = ref<string>('')


function createTodo(){
  if (todoTitle.value === '') return
  todos.value.push({
    id: Date.now(),
    title: todoTitle.value,
    completed: false
  })

  todoTitle.value = ''
}

function todoDelete(todoId: number){
  todos.value = todos.value.filter(t=> t.id !== todoId)
}

function todoCompleted(todoId: number){

  const todo = todos.value.find(t=>t.id === todoId)
  if (todo) {
    todo.completed = !todo.completed
  }
}

const countCompletedTodos = computed(()=>{
 return todos.value.filter(t=> t.completed).length
})

const sortTodos = computed(()=>{
  return [...todos.value].sort((a, b) => Number(a.completed) - Number(b.completed ))
})


</script>

<template>

<div>

<input v-model="todoTitle" placeholder="Add a Todo">

<button @click="createTodo">Add</button>
<p> Completed Todos: {{ countCompletedTodos }}</p>

<TodoComponent
  @toggle="todoCompleted"
  @delete="todoDelete"
  v-for="todo in sortTodos"
  :key="todo.id"
  :todo="todo"
/>


</div>
</template>

<style scoped></style>
