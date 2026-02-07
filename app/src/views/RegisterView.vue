<template>
  <div class="container">
    <input type="email" v-model="form.email" placeholder="email">
    <input type="text" v-model="form.name" placeholder="name">
    <input type="date" v-model="form.date" placeholder="date">
    <input type="password" v-model="form.password" placeholder="password">
    <input type="submit" value="Войти" @click="register()">
  </div>
</template>

<script>

export default {
  data(){
    return {
      form: {
        email: "",
        name: "",
        date: "",
        password: "",
        is_admin: 0,
      }
    }
  },
  async mounted(){
    let request = await fetch("http://127.0.0.1:8000/api/courses")
    this.courses = await request.json()
  },
  methods: {
    async register(){
      let headers = new Headers()
      headers.append("Content-Type", "application/json")
      let request = await fetch("http://127.0.0.1:8000/api/register",{
        method: "POST",
        headers: headers,
        body: JSON.stringify(this.form)
      })
      .then(response => {return response.json()})
      .then(window.location.href = "/login")
    }
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 3px rgba(37, 37, 37, 0.2);
    }
    
</style>
