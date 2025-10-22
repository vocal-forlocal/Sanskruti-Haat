<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>India's Hidden Treasures - Discover Lesser-Known States & Cultures</title>
    <link rel="stylesheet" href="sanskrutihaatproject1.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Navigation Bar -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">
                <h1>India's Hidden Treasures</h1>
            </div>
            <ul class="nav-menu" id="navMenu">
                <li><a href="#home" class="nav-link">Home</a></li>
                <li><a href="#about" class="nav-link">About</a></li>
                <li><a href="#states" class="nav-link">States</a></li>
                <li><a href="#shop" class="nav-link">Shop Crafts</a></li>
                <li><a href="#contact" class="nav-link">Contact</a></li>
                <li><a href="#cart" class="nav-link cart-link">🛒 Cart (<span id="cart-count">0</span>)</a></li>
            </ul>
            <div class="hamburger" id="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>
  <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-overlay">
            <div class="hero-content">
                <h1 class="hero-title">Discover India's Hidden Cultural Gems</h1>
                <p class="hero-subtitle">Explore the Rich Heritage of 15 Lesser-Known Indian States</p>
                <a href="#states" class="btn btn-primary">Explore States</a>
                <a href="#shop" class="btn btn-secondary">Shop Handmade Crafts</a>
            </div>
        </div>
    </section>
  <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            <h2 class="section-title">Our Mission</h2>
            <div class="about-content">
                <p>We have created this platform to celebrate and spread awareness about the rich culture and traditions of India's lesser-known states. While states like Rajasthan, Kerala, and Goa often receive widespread recognition, many other states possess equally vibrant cultures, unique traditions, and exceptional artistry that remain undiscovered by many.</p>
                <p>On this website, you can:</p>
                <ul class="feature-list">
                    <li><strong>Learn</strong> about the unique cultures and traditions of 15 lesser-known Indian states</li>
                    <li><strong>Discover</strong> traditional art forms, crafts, and dance styles</li>
                    <li><strong>Explore</strong> the communities and their living heritage</li>
                    <li><strong>Purchase</strong> authentic handmade crafts created by us, supporting these cultural traditions</li>
                    <li><strong>Share</strong> these treasures with others and help preserve India's diverse heritage</li>
                </ul>
                <p>By purchasing and using these handmade crafts, you become a cultural ambassador, helping to spread awareness and appreciation for these beautiful traditions.</p>
            </div>
        </div>
    </section>
  <!-- States Section -->
    <section id="states" class="states">
        <div class="container">
            <h2 class="section-title">Explore 15 Lesser-Known States</h2>
            <p class="section-subtitle">Click on any state to discover its unique culture, traditions, art, craft, and dance forms</p>
          <div class="states-grid" id="statesGrid">
                <!-- States will be dynamically loaded -->
            </div>
        </div>
    </section>
  <!-- State Modal -->
    <div id="stateModal" class="modal">
        <div class="modal-content">
            <span class="close-modal">&times;</span>
            <div id="modalBody">
                <!-- Content will be dynamically loaded -->
            </div>
        </div>
    </div>
  <!-- Shop Section -->
    <section id="shop" class="shop">
        <div class="container">
            <h2 class="section-title">Shop Handmade Crafts</h2>
            <p class="section-subtitle">Each purchase supports cultural preservation and artisan communities"
          <div class="filter-bar">
                <select id="stateFilter" class="filter-select">
                    <option value="all">All States</option>
                </select>
                <select id="categoryFilter" class="filter-select">
                    <option value="all">All Categories</option>
                    <option value="textile">Textiles</option>
                    <option value="pottery">Pottery</option>
                    <option value="jewelry">Jewelry</option>
                    <option value="painting">Paintings</option>
                    <option value="wood">Woodwork</option>
                    <option value="metal">Metalwork</option>
                    <option value="other">Other</option>
                </select>
            </div>
          <div class="products-grid" id="productsGrid">
                <!-- Products will be dynamically loaded -->
            </div>
        </div>
    </section>
  <!-- Cart Section -->
    <section id="cart" class="cart-section">
        <div class="container">
            <h2 class="section-title">Shopping Cart</h2>
            <div id="cartItems" class="cart-items">
                <p class="empty-cart">Your cart is empty. Start shopping to add items!</p>
            </div>
            <div class="cart-summary" id="cartSummary" style="display: none;">
                <h3>Order Summary</h3>
                <p>Total Items: <span id="totalItems">0</span></p>
                <p>Subtotal: ₹<span id="subtotal">0</span></p>
                <p>Shipping: ₹<span id="shipping">0</span></p>
                <h3>Total: ₹<span id="total">0</span></h3>
                <button class="btn btn-primary" onclick="checkout()">Proceed to Checkout</button>
            </div>
        </div>
    </section>
  <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title">Get In Touch</h2>
            <div class="contact-content">
                <form class="contact-form" id="contactForm">
                    <input type="text" placeholder="Your Name" required>
                    <input type="email" placeholder="Your Email" required>
                    <input type="text" placeholder="Subject" required>
                    <textarea placeholder="Your Message" rows="5" required></textarea>
                    <button type="submit" class="btn btn-primary">Send Message</button>
                </form>
                <div class="contact-info">
                    <h3>Connect With Us</h3>
                    <p>Have questions about our crafts or the cultures we represent? We'd love to hear from you!</p>
                    <div class="social-links">
                        <a href="#" class="social-icon">Facebook</a>
                        <a href="#" class="social-icon">Instagram</a>
                        <a href="#" class="social-icon">Twitter</a>
                        <a href="#" class="social-icon">YouTube</a>
                    </div>
                </div>
            </div>
        </div>
    </section>
  <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2025 India's Hidden Treasures. Celebrating India's diverse cultural heritage.</p>
            <p>Preserving traditions, one craft at a time.</p>
        </div>
    </footer>
  <script src="sanskrutihaatproject1.js"></script>
</body>
</html>
