<template>
  <nav class="navbar">
    <h2 class="logo">Ethan</h2>

    <ul class="nav-links">
      <li><a href="#home">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</template>

<style scoped>
.navbar{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    background:#ffffff;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 10%;
    box-shadow:0 2px 10px rgba(0,0,0,.08);
    z-index:1000;
}

.logo{
    color:#2563eb;
    font-weight:700;
}

.nav-links{
    display:flex;
    gap:25px;
}

.nav-links a{
    color:#1e293b;
    font-weight:500;
    transition:.3s;
}

.nav-links a:hover{
    color:#2563eb;
    border-bottom:2px solid #2563eb;
    padding-bottom:4px;
}

@media(max-width:768px){
    .navbar{
        flex-direction:column;
        gap:10px;
    }

    .nav-links{
        gap:15px;
    }
}
</style>