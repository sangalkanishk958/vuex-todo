<template>
<div>
    <Todo v-for="(todo,index) in todos" :key="index" :todo="todo" />
</div>
</template>

<script>
import Todo from './Todo.vue';
// import { mapState } from 'vuex';

export default {
    name: "TodoList",
    components: {
        Todo
    },
    computed: {
      // ...mapState({
      //   todos:'todos'
      // })

      todos() {
        return this.$store.state.todos
      }
    }
}
</script>

<style>

</style>
