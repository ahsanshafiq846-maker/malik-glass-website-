<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
  <title>Malik Glass & Aluminium Work</title>  
  
  <style>  
    *{  
      margin:0;  
      padding:0;  
      box-sizing:border-box;  
      font-family: Arial, sans-serif;  
    }  
  
    body{  
      background:#ffffff;  
      color:#222;  
      line-height:1.6;  
    }  
  
    header{  
      background:#fff;  
      padding:20px 8%;  
      display:flex;  
      justify-content:space-between;  
      align-items:center;  
      box-shadow:0 2px 10px rgba(0,0,0,0.08);  
      position:sticky;  
      top:0;  
      z-index:1000;  
    }  
  
    .logo{  
      font-size:28px;  
      font-weight:bold;  
      color:#0d6efd;  
    }  
  
    nav a{  
      text-decoration:none;  
      color:#333;  
      margin-left:25px;  
      font-weight:600;  
      transition:0.3s;  
    }  
  
    nav a:hover{  
      color:#0d6efd;  
    }  
  
    .hero{  
      min-height:90vh;  
      display:flex;  
      align-items:center;  
      justify-content:center;  
      text-align:center;  
      padding:40px 8%;  
      background:linear-gradient(rgba(255,255,255,0.9), rgba(255,255,255,0.95)),  
      url('https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?auto=format&fit=crop&w=1500&q=80');  
      background-size:cover;  
      background-position:center;  
    }  
  
    .hero-content h1{  
      font-size:55px;  
      margin-bottom:20px;  
      color:#111;  
    }  
  
    .hero-content p{  
      font-size:20px;  
      color:#555;  
      margin-bottom:30px;  
    }  
  
    .btn{  
      display:inline-block;  
      padding:14px 30px;  
      background:#0d6efd;  
      color:#fff;  
      text-decoration:none;  
      border-radius:5px;  
      margin:10px;  
      transition:0.3s;  
    }  
  
    .btn:hover{  
      background:#084298;  
    }  
  
    section{  
      padding:80px 8%;  
    }  
  
    .section-title{  
      text-align:center;  
      margin-bottom:50px;  
    }  
  
    .section-title h2{  
      font-size:40px;  
      color:#111;  
    }  
  
    .services{  
      display:grid;  
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));  
      gap:25px;  
    }  
  
    .service-box{  
      background:#fff;  
      padding:30px;  
      border-radius:10px;  
      box-shadow:0 2px 10px rgba(0,0,0,0.08);  
      transition:0.3s;  
      text-align:center;  
    }  
  
    .service-box:hover{  
      transform:translateY(-5px);  
    }  
  
    .service-box h3{  
      margin-bottom:15px;  
      color:#0d6efd;  
    }  
  
    .about{  
      display:grid;  
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));  
      gap:40px;  
      align-items:center;  
    }  
  
    .about img{  
      width:100%;  
      border-radius:10px;  
    }  
  
    .gallery{  
      display:grid;  
      grid-template-columns:repeat(auto-fit,minmax(280px,1fr));  
      gap:20px;  
    }  
  
    .gallery img{  
      width:100%;  
      border-radius:10px;  
      height:250px;  
      object-fit:cover;  
    }  
  
    .contact-box{  
      background:#f8f9fa;  
      padding:40px;  
      border-radius:10px;  
      text-align:center;  
    }  
  
    footer{  
      background:#111;  
      color:#fff;  
      text-align:center;  
      padding:20px;  
    }  
  
    .whatsapp{  
      position:fixed;  
      bottom:20px;  
      right:20px;  
      background:#25D366;  
      color:#fff;  
      padding:15px 20px;  
      border-radius:50px;  
      text-decoration:none;  
      font-weight:bold;  
      box-shadow:0 2px 10px rgba(0,0,0,0.2);  
    }  
  
    @media(max-width:768px){  
      .hero-content h1{  
        font-size:38px;  
      }  
  
      nav{  
        display:none;  
      }  
    }  
  </style>  
</head>  
  
<body>  
  
<header>  
  <div class="logo">Malik Glass & Aluminium</div>  
  
  <nav>  
    <a href="#home">Home</a>  
    <a href="#services">Services</a>  
    <a href="#about">About</a>  
    <a href="#gallery">Gallery</a>  
    <a href="#contact">Contact</a>  
  </nav>  
</header>  
  
<!-- HERO SECTION -->  
  
<section class="hero" id="home">  
  <div class="hero-content">  
  
    <h1>Modern Glass & Aluminium Solutions</h1>  
  
    <p>  
      Professional Glass Partition, Shop Fronts,  
      Tempered Glass, Shower Glass & Aluminium Work in Dubai  
    </p>  
  
    <a href="https://wa.me/971563400452" class="btn">  
      WhatsApp Now  
    </a>  
  
    <a href="#services" class="btn">  
      Our Services  
    </a>  
  
  </div>  
</section>  
  
<!-- SERVICES -->  
  
<section id="services">  
  
  <div class="section-title">  
    <h2>Our Services</h2>  
  </div>  
  
  <div class="services">  
  
    <div class="service-box">  
      <h3>Glass Partition</h3>  
      <p>Modern office and home glass partition installation.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Shop Fronts</h3>  
      <p>Stylish and durable shop front glass solutions.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Stair Glass</h3>  
      <p>Elegant stair glass railing work with premium finish.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Tempered Glass</h3>  
      <p>Strong safety tempered glass installation services.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Double Glass</h3>  
      <p>High quality double glass for offices and buildings.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Shower Glass</h3>  
      <p>Luxury shower glass cabins and bathroom solutions.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Mirrors</h3>  
      <p>Custom mirrors for homes, salons and commercial spaces.</p>  
    </div>  
  
    <div class="service-box">  
      <h3>Aluminium Work</h3>  
      <p>Professional aluminium doors, windows and frames.</p>  
    </div>  
  
  </div>  
</section>  
  
<!-- ABOUT -->  
  
<section id="about">  
  
  <div class="about">  
  
    <div>  
      <img src="https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&w=1200&q=80">  
    </div>  
  
    <div>  
      <h2>About Malik Glass & Aluminium Work</h2>  
  
      <br>  
  
      <p>  
        We provide premium glass and aluminium services across Dubai.  
        Our expert team specializes in glass partitions, shop fronts,  
        shower glass, mirrors, stair glass and aluminium solutions  
        with modern designs and professional finishing.  
      </p>  
  
      <br>  
  
      <p>  
        Customer satisfaction and quality work are our top priorities.  
      </p>  
  
    </div>  
  
  </div>  
  
</section>  
  
<!-- GALLERY -->  
  
<section id="gallery">  
  
  <div class="section-title">  
    <h2>Our Projects</h2>  
  </div>  
  
  <div class="gallery">  
  
    <img src="https://images.unsplash.com/photo-1494526585095-c41746248156?auto=format&fit=crop&w=1000&q=80">  
  
    <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?auto=format&fit=crop&w=1000&q=80">  
  
    <img src="https://images.unsplash.com/photo-1484154218962-a197022b5858?auto=format&fit=crop&w=1000&q=80">  
  
    <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?auto=format&fit=crop&w=1000&q=80">  
  
  </div>  
  
</section>  
  
<!-- CONTACT -->  
  
<section id="contact">  
  
  <div class="section-title">  
    <h2>Contact Us</h2>  
  </div>  
  
  <div class="contact-box">  
  
    <h3>Malik Glass & Aluminium Work</h3>  
  
    <br>  
  
    <p>📍 Deira Dubai</p>  
  
    <p>📞 0563400452</p>  
  
    <p>💬 WhatsApp Available</p>  
  
    <br>  
  
    <a href="https://wa.me/971563400452" class="btn">  
      Chat on WhatsApp  
    </a>  
  
  </div>  
  
</section>  
  
<!-- FOOTER -->  
  
<footer>  
  <p>  
    © 2026 Malik Glass & Aluminium Work | All Rights Reserved  
  </p>  
</footer>  
  
<!-- WHATSAPP FLOAT BUTTON -->  
  
<a class="whatsapp" href="https://wa.me/971563400452">  
  WhatsApp  
</a>  
  
</body>  
</html>  
  
