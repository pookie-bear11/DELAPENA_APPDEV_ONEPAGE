<template>
  <section id="about" class="about">
    <div class="about-card">

      <h2>About Me</h2>

      <p>
        Hi! I'm Ethan Gabriel, an aspiring web developer currently learning
        HTML, CSS, JavaScript, and Nuxt 3. I enjoy creating simple and
        responsive websites while continuously improving my programming skills.
      </p>

      <h3>Skills</h3>

      <div class="skills">
        <span>HTML</span>
        <span>CSS</span>
        <span>JavaScript</span>
        <span>Nuxt 3</span>
      </div>

    </div>
  </section>
</template>

<style scoped>
.about{
    background:#f8fafc;
}

.about-card{
    max-width:800px;
    margin:auto;
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 10px 30px rgba(0,0,0,.08);
    text-align:center;
    transition:all .3s ease;
}

.about-card:hover{
    transform:translateY(-8px);
    box-shadow:0 15px 35px rgba(37,99,235,.15);
}

.about p{
    margin:20px 0;
    color:#475569;
}

.skills{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:15px;
    margin-top:20px;
}

.skills span{
    background:#2563eb;
    color:white;
    padding:10px 18px;
    border-radius:30px;
    font-weight:500;
}
</style>