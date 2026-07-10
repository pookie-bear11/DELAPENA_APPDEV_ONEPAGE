<template>
  <section id="home" class="hero">
    <div class="hero-content">

      <img src="/profile.jpg" alt="Profile Picture" class="profile">

      <div class="hero-text">
        <h1>Hello, I'm <span>Ethan Gabriel</span></h1>

        <p>
          Aspiring Web Developer | HTML | CSS | JavaScript | Nuxt 3
        </p>

        <a href="#contact" class="btn">Contact Me</a>
      </div>

    </div>
  </section>
</template>

<style scoped>
.hero{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#2563eb,#3b82f6);
    color:white;
}

.hero-content{
    display:flex;
    align-items:center;
    justify-content:center;
    gap:60px;
    flex-wrap:wrap;
}

.profile{
    width:260px;
    height:260px;
    border-radius:50%;
    object-fit:cover;
    border:6px solid white;
}

.hero-text{
    max-width:500px;
}

.hero p{
    color:white;
    margin:15px 0 25px;
}

@media(max-width:768px){
    .hero-content{
        flex-direction:column;
        text-align:center;
    }

    .profile{
        width:200px;
        height:200px;
    }
}
.hero h1 span{
    color: #facc15;
}
</style>