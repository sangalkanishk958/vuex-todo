<template>
<div style="width:250px; margin:5px auto">
    <div style="display:flex; justify-content: space-between;"></div>
    <span :class="{completed:todo.completed}" @click="toggleTodostatus(todo)">{{ todo.title }}</span>
<button @click="deleteTodo(todo)">Delete</button>
</div>
</template>

<script>
import { mapActions } from 'vuex';
export default{
    name:"Todo",
    props:["todo"],
    methods:{
        ...mapActions({
            deleteTodo:'deleteTodo',
            toggleTodostatus:'toggleTodostatus'
        })
        // deleteTodo(){
        //     this.$store.dispatch("deleteTodo",this.todo)
        // },
        // toggleTodostatus(){
        //     this.$store.dispatch('toggleTodostatus',this.todo)
        // }
    }
}

</script>

<style scoped>
.completed{
    text-decoration: line-through;
}


</style>