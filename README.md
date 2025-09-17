<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A-star Tours</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #fff;
      color: #333;
    }
    header {
      background: #b80000;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2rem;
    }
    header p {
      margin: 0.5rem 0 0;
      font-size: 1.2rem;
      color: #ffd700;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #ffcc00;
      padding: 0.5rem;
    }
    nav a {
      margin: 0 1rem;
      color: #b80000;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    section {
      padding: 2rem;
      text-align: center;
    }
    .highlight {
      color: #b80000;
      font-weight: bold;
    }
    .btn {
      background: #b80000;
      color: white;
      padding: 0.7rem 1.5rem;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 1rem;
    }
    .btn:hover {
      background: #ffcc00;
      color: #b80000;
    }
    footer {
      background: #b80000;
      color: white;
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>A-star Tours</h1>
    <p>Your Journey, Our Expertise ✈️</p>
  </header>  <nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </nav>  <section id="about">
    <h2>About Us</h2>
    <p>At <span class="highlight">A-star Tours</span>, we turn travel dreams into unforgettable memories. With years of trusted experience, we bring you hassle-free and customized travel services across India and beyond.</p>
  </section>  <section id="services">
    <h2>Our Services</h2>
    <p>✔ Customized Tour Packages<br/>✔ Hassle-free Bookings<br/>✔ Incredible India Experiences<br/>✔ Flights, Hotels & Transport</p>
    <button class="btn">Plan Your Trip</button>
  </section>  <section id="gallery">
    <h2>Gallery</h2>
    <p>[Add travel photos here – Goa, Kerala, Manali, etc.]</p>
  </section>  <section id="contact">
    <h2>Contact Us</h2>
    <p>📞 Call / WhatsApp: <strong>9867174788 | 8850633367</strong></p>
    <p>📧 Email: <strong>astar.tours@gmail.com</strong></p>
    <p>📍 Based in Mumbai, India</p>
    <button class="btn" onclick="window.location.href='https://wa.me/919867174788'">Chat on WhatsApp</button>
  </section>  <footer>
    <p>© 2025 A-star Tours | Trusted Journeys, Unforgettable Destinations</p>
  </footer>
</body>
</html>
