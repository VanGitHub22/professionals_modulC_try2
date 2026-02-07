<template>
  <div class="container">
    <div class="row" v-for="course in courses.data" :key="course.id">
        <p>{{ course.name }}</p>
        <p>{{ course.description }}</p>
        <p>{{ course.duration }}</p>
        <p>{{ course.price }}р</p>
        <p>{{ course.start_date }}</p>
        <p>{{ course.end_date }}</p>
        <div class="countble">
          <p @click="minus(course)">-</p>
          <p>{{ course.count }}</p>
          <p @click="plus(course)">+</p>
        </div>
    </div>
  </div>
</template>

<script>

export default {
  data(){
    return {
      courses: [],
    }
  },
  async mounted(){
    let request = await fetch("http://127.0.0.1:8000/api/courses")
    this.courses = await request.json()
    await this.courses.data.forEach(el => {
      el.count = 0
    });
  },
  methods: {
    minus(course){
      if(course.count == 0){
        alert("Нельзя сделать меньше 0")
      } else{
        course.count--
      }
    },
    plus(course){
      if(course.count == 2){
        alert("Товар закончился")
      } else{
        course.count++
      }
    }
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 3px rgba(37, 37, 37, 0.2);
    }
    .countble{
      display: flex;
    }

    .countble p{
      border: 1px solid #000;
      padding: 5px;
      cursor: pointer;
    }
    
</style>
