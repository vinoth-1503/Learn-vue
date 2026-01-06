<template>
    <form @submit.prevent="submitForm">
      <input type="text" placeholder="Name" v-model="form.name">
      <input type="text" placeholder="Role" v-model="form.role">
      <input type="number" placeholder="Salary" v-model="form.salary">
      <button type="submit">{{ isEdit ? 'Update':'Add' }} Employee</button>
      <button type="button" v-if="isEdit" @click="$emit('cancel')">Cancel</button>
    </form>
</template>

<script setup>
import { ref, watch } from 'vue';

  const form = ref({
    id:null,
    name:'',
    role:'',
    salary:null
  })

  const emit = defineEmits(['save', 'cancel'])
  
  function submitForm(){
    emit('save', form.value)
    form.value = {
       id:null,
       name:'',
       role:'',
       salary:null
    }
  }

  const props = defineProps({
    isEdit:Boolean,
    selectEmp:Object
  })

  watch(
    function () {
      return props.selectEmp
    },
    function (newVal){
      if(newVal){
        form.value = {...newVal}
      }else{
        form.value = {
          id:null,
          name:'',
          role:'',
          salary:null
        }
      }
    },
    {
      immediate: true
    }
  )
</script>

