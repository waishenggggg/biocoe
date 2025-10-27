<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Biocoe Sdn Bhd</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f8f9fa;
      color: #333;
    }
    .top-bar {
      background: linear-gradient(to right, #4d7760, #a6cdb2);
      display: flex;
      align-items: center;
      padding: 0.5rem 2rem;
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 1000;
      height: 60px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      scroll-behavior: smooth;
    }
    .top-bar img {
      height: 40px;
      margin-right: 1rem;
    }
    .top-bar h1 {
      font-size: 1.2rem;
      color: #222;
      margin: 0;
    }
    header {
      margin-top: 60px;
      text-align: center;
      padding: 3rem 2rem 0 2rem;
    }
    header h1 {
      font-size: 3.5rem;
      font-weight: bold;
      margin-bottom: 0.5rem;
      color: #222;
    }
    header p {
      font-size: 1.5rem;
      font-weight: 500;
      margin: 0 0 2rem 0;
      color: #555;
    }
    .hero-image {
      width: 100%;
      height: 500px;
      object-fit: cover;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 2rem;
      background-color: #fff;
      padding: 1rem 0;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    }
    nav a {
      text-decoration: none;
      color: #333;
      font-weight: 600;
    }
    section {
      padding: 3rem 2rem;
      max-width: 1000px;
      margin: auto;
    }
    .products, .farm-photos, .process, .certificates {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 2rem;
    }
    .product-card, .farm-photo, .process-step, .certificate {
      background: white;
      border-radius: 8px;
      padding: 1rem;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .product-card img, .farm-photo img, .process-step img, .certificate img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 4px;
    }
    footer {
      background-color: #343a40;
      color: white;
      text-align: center;
      padding: 2rem 1rem;
    }
    form {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }
    input, textarea {
      padding: 0.8rem;
      font-size: 1rem;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      padding: 0.8rem;
      background-color: #28a745;
      color: white;
      border: none;
      border-radius: 5px;
      font-size: 1rem;
      cursor: pointer;
    }
    .farm-row {
    display: flex;
    flex-wrap: nowrap;
    justify-content: space-between;
    align-items: stretch;
    margin-bottom: 0;
  }
  .farm-row.reverse {
    flex-direction: row-reverse;
  }
  .farm-desc {
    width: 50%;
    padding: 2rem;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #fff;
  }
  .farm-image {
    width: 57%;
  }
  .farm-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  .full-left {
    margin-left: -50vw;
    padding-left: 50vw;
  }
  .full-right {
    margin-right: -50vw;
    padding-right: 50vw;
  }
  .farm-image img {
    width: 100%;
    height: 300px;
    object-fit: cover;
    display: block;
  }
  .certificates {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    justify-content: center;
  }
  .certificate {
    flex: 1 1 300px;
    max-width: 300px;
  }
  .certificate img {
    width: 100%;
    height: auto;
    object-fit: contain;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }
  body {
    font-family: 'Inter', sans-serif;
    margin: 0;
    padding: 0;
    background-color: #fefdf9;
    color: #333;
  }
  section {
    padding: 3rem 2rem;
    max-width: 1000px;
    margin: auto;
    border-radius: 8px;
    margin-bottom: 30px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  }
  #about {
    background-color: #fff2db;
  }
  #products {
    background-color: #f2faff;
  }
  #farm {
    background-color: #daf7ff;
  }
  #process {
    background-color: #ffe1e1;
  }
  #certification {
    background-color: #eaffea;
  }
  #location {
    background-color: #f0f8ff;
  }
  #contact {
    background-color: #fff8e5;
  }
  </style>
</head>
<body>
  <div class="top-bar">
    <a href="#" style="display: flex; align-items: center; text-decoration: none;">
      <img src="biocoe_logo_transparent.png" alt="Biocoe Logo" style="height: 40px; margin-right: 0.5rem;">
      <h1 style="font-size: 1.2rem; color: #222; margin: 0;">Biocoe</h1>
    </a>
  </div>

  <header>
    <h1>Biocoe Sdn Bhd</h1>
    <p>Fresh Fresh Fresh</p>
    <img class="hero-image" src="pen.jpg" alt="Farm Hero Image">
  </header>


  <nav>
    <a href="#about">About</a>
    <a href="#products">Products</a>
    <a href="#farm">Our Farm</a>
    <a href="#process">How It’s Grown</a>
    <a href="#certification">Product Qualification</a>
    <a href="#location">Our Location</a>
    <a href="#contact">Contact Us</a>
  </nav>

  <section id="about">
    <h2>About Us</h2>
    <p>Biocoe Sdn Bhd is a Malaysian mushroom farm specializing in fresh oyster mushrooms. We grow and supply premium-quality grey, blue, and white oyster mushrooms, using sustainable farming practices to deliver the freshest products to our customers.</p>
  </section>

  <section id="products">
    <h2>Our Products</h2>
    <div class="products">
      <div class="product-card">
        <img src="greyoystermushroom.jpg" alt="Grey Oyster Mushroom" />
        <h3>Grey Oyster Mushroom</h3>
      </div>
      <div class="product-card">
        <img src="blueoystermushroom.jpg" alt="Blue Oyster Mushroom" />
        <h3>Blue Oyster Mushroom</h3>
      </div>
      <div class="product-card">
        <img src="whiteoystermushroom.jpg" alt="White Oyster Mushroom" />
        <h3>White Oyster Mushroom</h3>
      </div>
    </div>
  </section>

  <section id="farm">
    <h2>Our Farm</h2>
    <div class="farm-row reverse">
      <div class="farm-desc">Our mushroom bag production area, where substrate is mixed and filled into bags before sterilization.</div>
      <div class="farm-image full-right"><img src="Mushroom bag.jpg" alt="Farm 1"></div>
    </div>
    <div class="farm-row">
      <div class="farm-desc">Logistics hub showing our delivery lorry, enabling wide distribution across Malaysia.</div>
      <div class="farm-image full-left"><img src="lorry.jpg" alt="Farm 2"></div>
    </div>
    <div class="farm-row reverse">
      <div class="farm-desc">White oyster mushroom bags cultivated in climate-controlled conditions.</div>
      <div class="farm-image full-right"><img src="White mushroom bag.jpg" alt="Farm 3"></div>
    </div>
    <div class="farm-row">
      <div class="farm-desc">Our cold room storage ensures freshness for all harvested mushrooms before packaging.</div>
      <div class="farm-image full-left"><img src="Cold Room.jpg" alt="Farm 4"></div>
    </div>
  </section>

  <section id="process">
    <h2>How It’s Grown</h2>
    <div class="process">
      <div class="process-step"><img src="Production.jpg" alt="Production"><h3>Production</h3></div>
      <div class="process-step"><img src="Inoculation.jpg" alt="Inoculate"><h3>Inoculate</h3></div>
      <div class="process-step"><img src="Cultivation.jpg" alt="Cultivation"><h3>Cultivation</h3></div>
      <div class="process-step"><img src="Packaging.jpg" alt="Packaging"><h3>Packaging</h3></div>
      <div class="process-step"><img src="Delivery.jpg" alt="Delivery"><h3>Delivery</h3></div>
    </div>
  </section>

  <section id="certification">
    <h2>Product Qualification</h2>
    <h3>Grey Oyster Mushroom</h3>
    <div class="certificates">
      <div class="certificate"><img src="grey_one.png" alt="Grey Certificate 1"></div>
      <div class="certificate"><img src="grey_two.png" alt="Grey Certificate 2"></div>
    </div>
  
    <h3>Blue Oyster Mushroom</h3>
    <div class="certificates">
      <div class="certificate"><img src="blue_one.png" alt="Blue Certificate 1"></div>
      <div class="certificate"><img src="blue_two.png" alt="Blue Certificate 2"></div>
    </div>
  </section>

  <section id="location">
    <h2>Our Location</h2>
    <p>Setor 6749, Jalan Bilut / Raub, Lurah Bilut, 28800 Bentong Raub, Pahang Malaysia.</p>
    <p>Operating Hours: Mon-Sat - 07:00 - 17:00</p>
    <iframe src="https://embed.waze.com/iframe?zoom=16&lat=3.591&lon=101.828&pin=1" width="100%" height="400" allowfullscreen></iframe>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <form>
      <input type="text" name="name" placeholder="Your Name" required>
      <input type="email" name="email" placeholder="Your Email" required>
      <input type="tel" name="phone" placeholder="Phone Number" required>
      <textarea name="inquiry" placeholder="Your Inquiry" rows="5" required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 Biocoe Sdn Bhd. All rights reserved.</p>
  </footer>
</body>
</html>
