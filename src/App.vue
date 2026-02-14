<template>
  <div id="app">
    <h1>Mental Health & Wellness System</h1>
    <MoodForm />
  </div>
</template>

<script>
import MoodForm from './components/MoodForm.vue';
export default { 
  components: { 
    MoodForm 
  } 
};
</script>

<style>
body { background-color: #f7fafc; margin: 0; }
#app { font-family: Avenir, Helvetica, Arial, sans-serif; -webkit-font-smoothing: antialiased; text-align: center; color: #2c3e50; margin-top: 60px; }
h1 { font-weight: 800; color: #2d3748; }
</style>