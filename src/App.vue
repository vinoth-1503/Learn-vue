<template>
  <h1>Employees</h1>
    <EmpForm @save="saveEmp" :isEdit="isEdit" :selectEmp="selectEmp" @cancel="resForm"/>
    <hr>
    <EmpList :employees="employees" @delete="delEmp" @edit="edEmp"/>
</template>

<script setup>
import { ref } from 'vue';
import EmpForm from './components/EmpForm.vue';
import EmpList from './components/EmpList.vue';

const employees = ref([])
let nextId = 1
const isEdit = ref(false)
const selectEmp = ref(null)

function saveEmp(emp){
  if(isEdit.value){
    const index = employees.value.findIndex(e => e.id === emp.id)
    employees.value[index] = emp
  }else{
  employees.value.push({...emp, id:nextId++})
  }
  resForm()
}

function delEmp(id){
  employees.value = employees.value.filter(emp => emp.id !== id)
}

function edEmp(em){
    selectEmp.value = {...em}
    isEdit.value = true
}

function resForm(){
  selectEmp.value = null
  isEdit.value =false
}
</script>

<style scoped>
  
</style>