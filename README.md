<!DOCTYPE html>
<html lang="en">
<head>

  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Room for Student</title>
  <style>
    h1{
        font-size: 50px;
      }
      
        
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f9;
      color: #333;
    }
    header {
      background-color: #1e3a8a;
      color: white;
      padding: 15px;
      text-align: center;
    }
    
    nav {
      margin-top: 10px;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
    }
    nav a:hover {
      text-decoration: underline;
    }
    main {
      padding: 20px;
    }
    section {
      margin-bottom: 40px;
    }
    h2 {
      color: white;
      text-align: center;
      background-color: #1e3a8a;
      font-size: 35px;
    }
    .room-listings {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }
    .room {
      background-color:white;
      border: 1px solid #090fc0;
      border-radius: 8px;
      padding: 15px;
      width: 300px;
    }
    .room img {
      width: 100%;
      border-radius: 5px;
    }
    .price {
      color: #1e3a8a;
      font-weight: bold;
      margin-top: 10px;
    }
    form label {
      display: block;
      margin-top: 10px;
      margin-bottom: 5px;
    }
    form input, form textarea {
      width: 100%;
      padding: 8px;
            background-color: white;

      border: 1px solid #2f32a5;
      border-radius: 5px;
    }
    form button {
      margin-top: 15px;
      padding: 10px 15px;
      background-color: #1e3a8a;
      color:white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    footer {
      text-align: center;
      background-color: oklab(37.907000000000004% -0.01073 -0.1374);
      color: white;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <h1>ROOM FOR RENT</h1>
    <nav>
      <a href="#">Rooms</a>
      <a href="">Contact</a>
    </nav>
  </header>

  <main>
    <section id="intro">
      <div class="header1">
        <h2>Welcome</h2>
      </div>
      <p>“Welcome to <B>ROOM FOR RENT</B>, your one-stop destination for finding the perfect room to rent. Whether you’re a student, a working professional, or someone seeking a cozy place to stay, we make the search simple, fast, and reliable. Explore a wide range of affordable and comfortable rooms tailored to fit your needs and lifestyle. With us, finding your next home is just a click away.”</p>
    </section>

    <section id="rooms">
      <h2>Available Rooms</h2>
  
      <div class="room-listings">
        <div class="room">
<H5><a href="#">Click here for more information</a></H5> 
<h3>For single person</h3>
          <p>Furnished, free Wi-Fi,free Electricity,15 minutes from college.</p>
          <p class="price">2500RS / month</p>
        </div>
        <div class="room">
          <H5><a href="#">Click here for more information</a></H5> 

          <h3>For two person</h3>
          <p>Includes utilities, study desk,with two bed.</p>
          <p class="price">3000RS / month</p>
        </div>
        
        </div>
      </div>
    </section>

    <section id="contact">
      <h2>Contact Us</h2>
      <form>
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>

        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="4" required></textarea>

        <button type="submit">Send</button>
      </form>
    </section>
  </main>

  <footer>
     <span id="year"></span> Room for Student. All Rights Reserved.</p>
  </footer>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>

</body>
</html>
