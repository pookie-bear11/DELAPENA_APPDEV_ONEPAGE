<script setup>
const projects = [
  {
    id: 1,
    title: "Portfolio Website",
    description: "A responsive personal portfolio built using Nuxt 3."
  },
  {
    id: 2,
    title: "Calculator",
    description: "A simple calculator made with JavaScript."
  },
  {
    id: 3,
    title: "To-Do List",
    description: "A basic task management application."
  }
]
</script>

<template>
  <section id="projects" class="projects">
    <h2>My Projects</h2>

    <div class="project-container">
      <div
        class="project-card"
        v-for="project in projects"
        :key="project.id"
      >
        <h3>{{ project.title }}</h3>
        <p>{{ project.description }}</p>

        <button class="btn">View Project</button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects{
    background:#eef2ff;
}

.project-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
    margin-top:40px;
}

.project-card{
    background:white;
    padding:25px;
    border-radius:18px;
    box-shadow:0 10px 25px rgba(0,0,0,.08);
    transition:.3s;
}

.project-card:hover{
    transform:translateY(-10px);
    box-shadow:0 15px 35px rgba(37,99,235,.2);
}

.project-card h3{
    margin-bottom:10px;
    color:#2563eb;
}

.project-card p{
    margin-bottom:20px;
}
</style>