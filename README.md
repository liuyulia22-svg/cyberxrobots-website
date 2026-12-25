# cyberxrobots-website
Official website of Cyber X Robots

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Cyber X Robots provides drone flight control hardware, GNSS modules, drone components and integrated technology solutions.">
  <title>Cyber X Robots | Drone Technology & Integrated Solutions</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: Arial, sans-serif;
      background: #071426;
      color: #f4f8ff;
      line-height: 1.6;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 22px 8%;
      border-bottom: 1px solid #20364f;
    }
    .logo { font-size: 23px; font-weight: bold; color: #fff; }
    .logo span { color: #21c7df; }
    nav a {
      color: #d4e2f2;
      text-decoration: none;
      margin-left: 24px;
      font-size: 14px;
    }
    .hero {
      padding: 110px 8% 100px;
      background: radial-gradient(ellipse at 80% 30%, #123d63, #071426 65%);
    }
    .tag {
      color: #21c7df;
      letter-spacing: 3px;
      font-size: 12px;
      font-weight: bold;
    }
    h1 {
      font-size: clamp(38px, 6vw, 68px);
      line-height: 1.12;
      max-width: 850px;
      margin: 22px 0;
    }
    h1 span { color: #21c7df; }
    .hero p {
      max-width: 650px;
      color: #b8c9dc;
      font-size: 17px;
    }
    .btn {
      display: inline-block;
      margin-top: 32px;
      padding: 14px 25px;
      background: #12bcd5;
      color: #061426;
      text-decoration: none;
      font-weight: bold;
      border-radius: 4px;
    }
    section { padding: 75px 8%; }
    .section-title { font-size: 34px; margin-bottom: 16px; }
    .intro { color: #afc1d4; max-width: 700px; }
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      margin-top: 35px;
    }
    .card {
      background: #10243a;
      border: 1px solid #203b56;
      padding: 28px;
      border-radius: 8px;
    }
    .card h3 { color: #31cce0; margin-bottom: 12px; }
    .card p { color: #b5c5d6; font-size: 14px; }
    .contact { background: #10243a; text-align: center; }
    footer {
      padding: 25px 8%;
      text-align: center;
      color: #8499ae;
      font-size: 13px;
    }
    @media(max-width:650px) {
      header { flex-direction: column; gap: 15px; }
      nav a { margin: 0 7px; }
      .hero { padding: 75px 7%; }
      section { padding: 55px 7%; }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">CYBER X <span>ROBOTS</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#products">Products</a>
    <a href="#solutions">Solutions</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<main>
  <section class="hero" id="home">
    <div class="tag">DRONE TECHNOLOGY · HARDWARE · INTEGRATION</div>
    <h1>Build What's Next <span>in the Sky.</span></h1>
    <p>
      Explore drone flight control hardware, navigation modules
      and essential components designed to support your next
      drone development project.
    </p>
    <a class="btn" href="#products">Explore Our Products →</a>
  </section>

  <section id="about">
    <div class="tag">WHO WE ARE</div>
    <h2 class="section-title">Technology That Moves Ideas Forward.</h2>
    <p class="intro">
      Cyber X Robots focuses on drone technology, flight control
      hardware and essential UAV components. We aim to help
      developers, integrators and businesses find the hardware
      and component solutions they need.
    </p>
  </section>

  <section id="products">
    <div class="tag">WHAT WE OFFER</div>
    <h2 class="section-title">Explore Our Products</h2>
    <p class="intro">
      Essential hardware for drone development and integration.
    </p>
    <div class="cards">
      <div class="card">
        <h3>Flight Controllers</h3>
        <p>Flight control hardware platforms for different drone development projects.</p>
      </div>
      <div class="card">
        <h3>GPS & GNSS Modules</h3>
        <p>Positioning and navigation hardware for drone systems.</p>
      </div>
      <div class="card">
        <h3>Power Modules</h3>
        <p>Power monitoring and distribution components for drone applications.</p>
      </div>
      <div class="card">
        <h3>Drone Accessories</h3>
        <p>Essential components and accessories for drone integration.</p>
      </div>
    </div>
  </section>

  <section id="solutions">
    <div class="tag">OUR APPROACH</div>
    <h2 class="section-title">More Than Individual Components.</h2>
    <p class="intro">
      From flight control hardware to supporting components,
      we help customers explore suitable combinations for
      their drone development and integration needs.
      Software and AI applications depend on the customer's
      own development and system integration.
    </p>
  </section>

  <section class="contact" id="contact">
    <div class="tag">LET'S CONNECT</div>
    <h2 class="section-title">Have a Drone Project in Mind?</h2>
    <p class="intro" style="margin:auto">
      Contact us to discuss your hardware requirements
      and explore possible solutions.
    </p>
    <a class="btn" href="mailto:YOUR-EMAIL@example.com">Contact Our Team →</a>
  </section>
</main>

<footer>
  © 2026 Cyber X Robots. All rights reserved.
</footer>

</body>
</html>
