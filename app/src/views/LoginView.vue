<template>
  <div class="container">
    <input type="email" v-model="form.email" placeholder="email">
    <input type="password" v-model="form.password" placeholder="password">
    <input type="submit" value="Войти" @click="login()">
  </div>
</template>

<script>

export default {
  data(){
    return {
      form: {
        email: "",
        password: "",
      }
    }
  },
  async mounted(){
  },
  methods: {
    login(){
      let headers = new Headers()
      headers.append("Content-Type", "application/json")
      fetch("http://127.0.0.1:8000/api/login", {
        method: "POST",
        headers: headers,
        body: JSON.stringify(this.form)
      }).then(response => {return response.json()})
      .then(data => {
          localStorage.setItem("token", data.token)
          window.location.href = "/course"
        }
      )
    }
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 3px rgba(37, 37, 37, 0.2);
    }
    
</style>
