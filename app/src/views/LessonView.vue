<template>
  <div class="container">
    <div class="row" v-for="course in courses.data" :key="course.id">
        <div @click="openLesson(course.id)">{{ course.name }}</div>
        <div v-for="lesson in lessons.data" :key="lesson.id">
          <div class="row" v-if="course.id == lesson.course_id">
            <p>{{ lesson.name }}</p>
            <p>{{ lesson.description }}</p>
            <p>{{ lesson.link }}</p>
            <p>{{ lesson.duration }}ч</p>
          </div>
        </div>
    </div>
  </div>
</template>

<script>

export default {
  data(){
    return {
      courses: [],
      lessons: [],
      lesson: 1
    }
  },
  async mounted(){
    let request = await fetch("http://127.0.0.1:8000/api/courses")
    this.courses = await request.json()
  },
  methods: {
    async openLesson(id){
      this.lesson = id
      let request = await fetch(`http://127.0.0.1:8000/api/courses/${this.lesson}`)
      this.lessons = await request.json()
    }
  }
}
</script>

<style>
    .row{
        box-shadow: 0 0 8px 3px rgba(37, 37, 37, 0.2);
    }
    
</style>
