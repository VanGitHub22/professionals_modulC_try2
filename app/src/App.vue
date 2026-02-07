<template>
  <nav>
    <div v-if="!isAuth">
      <router-link to="/login">Login</router-link> |
      <router-link to="/register">Register</router-link> |
    </div>
    <div v-else>
      <a href="#" @click.prevent="logout">Выйти</a>
    </div>
    <router-link to="/course">Course</router-link> |
    <router-link to="/Lesson">Lessons</router-link> |
  </nav>
  <router-view/>
</template>

<script>
export default {
  computed: {
    isAuth(){
      return !!localStorage.getItem("token")
    }
  },
  methods: {
    logout(){
      let token = localStorage.getItem("token")
      let headers = new Headers()
      headers.append("Content-Type", "application/json")
      headers.append("Authorization", `Bearer ${token}`)
      fetch("http://127.0.0.1:8000/api/logout", {
        method: "POST",
        headers: headers
      })
      .then(response => {
        return response.json()
      })
      .then(data => {
        console.log(data)
        localStorage.removeItem('token')
        window.location.reload()
      })
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
