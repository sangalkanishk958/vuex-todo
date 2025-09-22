<template>
<h1>Todo</h1>
<h3>Completed: {{completedTodos}}</h3>
<h3>Pending: {{ pendingTodos }}</h3>
<TodoList />
<TodoForm/>
</template>

<script>
import TodoForm from './components/TodoForm.vue';
import TodoList from './components/TodoList.vue';
import { mapGetters } from 'vuex';

export default {
    name: 'App',
    components: {
        TodoList,
        TodoForm,
    },
    computed:{
        ...mapGetters({
         completedTodos:"completedTodos",
         pendingTodos:"pendingTodos",
        }),
        // completedTodos(){
        //     return this.$store.getters.completedTodos
        // },
        // PendingTodos(){
        //     return this.$store.getters.PendingTodos
        // }
    }
}
</script>

<style>
#app {
    font-family: Avenir, Helvetica, Arial, sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-align: center;
    color: #2c3e50;
    margin-top: 60px;
}
</style>
