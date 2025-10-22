<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sanskruti Haat</title>

  <style>
     body {
      margin: 0;
      padding: 0;
      font-family: 'Times New Roman', serif;
      color: #fff8e7;
      text-align: center;
      position: relative;
      overflow-x: hidden;
    }

    /* Background image with transparency & blur */
    body::before {
      content: "";
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-image: url('sanskrutihaat.jpg') no-repeat center center/cover;
      opacity: 0.5; /* 50% transparency */
      filter: blur(40px); /* 40% blur */
      z-index: -1;
    }

    header {
      padding: 40px 20px 20px;
    }

    .image-gallery {
      display: flex;
      justify-content: center;
      gap: 25px;
      flex-wrap: wrap;
      margin-bottom: 40px;
    }

    .image-gallery img {
      width: 280px;
      height: 200px;
      border-radius: 15px;
      transition: transform 0.6s, box-shadow 0.6s;
      box-shadow: 0 4px 10px rgba(0,0,0,0.6);
      cursor: pointer;
    }

    .image-gallery img:hover {
      transform: scale(1.15) rotateY(10deg);
      box-shadow: 0 12px 25px rgba(255, 215, 0, 0.6);
    }

    .motto {
      font-size: 2rem;
      line-height: 1.5;
      font-weight: bold;
      margin: 60px 20px;
      background: rgba(0,0,0,0.5);
      display: inline-block;
      padding: 20px 40px;
      border-radius: 20px;
      text-shadow: 2px 2px 8px #000;
      text-decoration-color: #01224d;
    }

    footer {
      margin-top: 60px;
      padding: 20px;
      background: rgba(0,0,0,0.7);
      font-size: 1.2rem;
    }

    footer a {
      color: #f8d06a;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
    }

    footer a:hover {
      color: #fff;
      text-shadow: 0 0 10px #f8d06a;
    }
  </style>
</head>
<body>

  <header>
    <div class="image-gallery" style="color: antiquewhite;">
      <img src= "C:\Users\prade\OneDrive\Pictures\Screenshots\Screenshot 2025-10-17 234601.png" alt="Traditional Art 1">
      <img src="C:\Users\prade\OneDrive\Pictures\Screenshots\Screenshot 2025-10-17 234509.png" alt="Traditional Art 2">
      <img src="C:\Users\prade\OneDrive\Pictures\Screenshots\Screenshot 2025-10-17 234532.png" alt="Traditional Art 3">
    </div>
  </header>

  <section>
    <div class="motto">
      “Where Tradition Meets Today”<br>
      “Discover the Art of India’s Soul”
    </div>
  </section>

  <footer>
    Connect with us on Instagram:<br>
    <a href="https://www.instagram.com/sanskruti.haat_077/?igsh=MWh0OGxmMnU5bnFzag%3D%3D#" target="_blank">
      @sanskruti.haat_077
    </a>
  </footer>

</body>
</html>
  
