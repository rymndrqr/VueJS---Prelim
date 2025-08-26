<template>
  <div>
    <h2 style="font-weight: bold;">Student List</h2>
    <ul v-if="showList" display-style: none>
      <li v-for="(student, index) in students" :key="index">
        {{ student.name }} - Score: {{ student.score }}
        <span v-if="student.score >= 90" class="top-scorer"> (With Honors!)</span>
      </li>
    </ul>
    <p class="">Passing Students: {{ passingStudentsCount }}</p>
  </div>
</template>

<script>
export default {
  name: "Students",
  data() {
    return {
      showList: true,
      students: [
        { name: "Jarl", score: 99 },
        { name: "Jev", score: 95 },
        { name: "Dodax", score: 90 },
        { name: "Jay", score: 85 },
        { name: "Yonard", score: 80 },
        { name: "Axel", score: 75 },
        { name: "Janziel", score: 70}
      ]
    };
  },
  computed: {
    passingStudentsCount() {
      return this.students.filter(student => student.score >= 70).length;
    }
  }
};
</script>

<style scoped>
ul {
  list-style-type: none;
  margin: 20px;
  padding: 10px;
}

.top-scorer {
  color: green;
  font-weight: bold;
}

</style>