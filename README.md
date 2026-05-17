<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Travel Explorer</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f4f4f4;
      color:#333;
    }

    header{
      background:url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?q=80&w=1600&auto=format&fit=crop') center/cover no-repeat;
      height:100vh;
      color:white;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
    }

    header h1{
      font-size:60px;
      margin-bottom:20px;
      text-shadow:2px 2px 10px rgba(0,0,0,0.5);
    }

    header p{
      font-size:22px;
      margin-bottom:30px;
    }

    .btn{
      padding:15px 30px;
      background:#ff6600;
      color:white;
      border:none;
      border-radius:5px;
      text-decoration:none;
      font-size:18px;
      transition:0.3s;
    }

    .btn:hover{
      background:#e65c00;
    }

    nav{
      position:fixed;
      top:0;
      width:100%;
      background:rgba(0,0,0,0.7);
      padding:15px;
      z-index:1000;
    }

    nav ul{
      display:flex;
      justify-content:center;
      list-style:none;
      gap:30px;
    }

    nav a{
      color:white;
      text-decoration:none;
      font-size:18px;
    }

    section{
      padding:80px 10%;
    }

    .section-title{
      text-align:center;
      margin-bottom:40px;
      font-size:40px;
      color:#ff6600;
    }

    .destinations{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
    }

    .card{
      background:white;
      border-radius:10px;
      overflow:hidden;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-10px);
    }

    .card img{
      width:100%;
      height:220px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
    }

    .card-content h3{
      margin-bottom:10px;
    }

    .about{
      text-align:center;
      line-height:1.8;
      font-size:18px;
    }

    footer{
      background:#222;
      color:white;
      text-align:center;
      padding:20px;
    }

    @media(max-width:768px){
      header h1{
        font-size:40px;
      }

      header p{
        font-size:18px;
      }
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <nav>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#destinations">Destinations</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Hero Section -->
  <header id="home">
    <h1>Explore The World</h1>
    <p>Your adventure begins here</p>
    <a href="#destinations" class="btn">Discover More</a>
  </header>

  <!-- Destinations -->
  <section id="destinations">
    <h2 class="section-title">Popular Destinations</h2>

    <div class="destinations">

      <div class="card">
        <img src="https://images.unsplash.com/photo-1502602898657-3e91760cbb34?q=80&w=1200&auto=format&fit=crop" alt="Paris">
        <div class="card-content">
          <h3>Paris</h3>
          <p>The city of love and lights awaits you.</p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1549693578-d683be217e58?q=80&w=1200&auto=format&fit=crop" alt="Maldives">
        <div class="card-content">
          <h3>Maldives</h3>
          <p>Relax on beautiful beaches with crystal-clear water.</p>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1526481280695-3c4691f8f5e6?q=80&w=1200&auto=format&fit=crop" alt="Dubai">
        <div class="card-content">
          <h3>Dubai</h3>
          <p>Experience luxury, skyscrapers, and desert adventures.</p>
        </div>
      </div>

    </div>
  </section>

  <!-- About -->
  <section id="about">
    <h2 class="section-title">About Us</h2>

    <div class="about">
      <p>
        Travel Explorer helps you discover amazing places around the world.
        We provide the best travel experiences, guides, and adventure packages
        for every traveler.
      </p>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2 class="section-title">Contact</h2>

    <div class="about">
      <p>Email: travel@example.com</p>
      <p>Phone: +91 98765 43210</p>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2026 Travel Explorer | All Rights Reserved</p>
  </footer>

</body>
</html>
