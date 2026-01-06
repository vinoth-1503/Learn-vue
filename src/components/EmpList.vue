<template>
   <table border="1" cellpadding="10">
    <thead>
        <tr>
            <th>Id</th>
            <th>Name</th>
            <th>Role</th>
            <th>Salary</th>
            <th>Action</th>
        </tr>
    </thead>
    <tbody>
        <tr v-for="emp in employees" :key="emp.id">
            <td>{{ emp.id }}</td>
            <td>{{ emp.name }}</td>
            <td>{{ emp.role }}</td>
            <td>{{ emp.salary }}</td>
            <td>
                <button @click="$emit('edit', emp)">Edit</button>
                <button @click="$emit('delete', emp.id)">Delete</button>
            </td>
        </tr>
        <tr v-if="employees.length === 0">
                <td colspan="5">No Employee</td>
        </tr>
    </tbody>
   </table>
</template>

<script setup>
    const props = defineProps({
        employees:Array
    })

    const emit = defineEmits(['edit', 'delete'])
   
</script>

