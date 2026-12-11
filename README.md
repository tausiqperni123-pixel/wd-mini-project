
<!DOCTYPE html>
<html>
<head>
    <title>Healthcare Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f4faff;
        }

        header {
            background: #087e8b;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #055b66;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        .home {
            text-align: center;
            padding: 60px 20px;
            background: linear-gradient(to right, #b2f0e8, #e0f7fa);
        }

        .home h2 {
            color: #087e8b;
            font-size: 35px;
        }

        .home p {
            margin: 20px;
            font-size: 18px;
        }

        .btn {
            background: #087e8b;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        section {
            padding: 40px;
            text-align: center;
        }

        h2 {
            color: #087e8b;
            margin-bottom: 25px;
        }

        .services {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .card {
            background: white;
            padding: 25px;
            width: 220px;
            border-radius: 10px;
            box-shadow: 0 2px 10px #ccc;
        }

        .card h3 {
            color: #087e8b;
            margin-bottom: 10px;
        }

        form {
            max-width: 400px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 2px 10px #ccc;
        }

        input, select {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        footer {
            background: #055b66;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>HealthCare Hospital</h1>
    <p>Your Health, Our Priority</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#doctors">Doctors</a>
    <a href="#appointment">Appointment</a>
    <a href="#contact">Contact</a>
</nav>

<div class="home" id="home">
    <h2>Welcome to HealthCare Hospital</h2>
    <p>We provide quality healthcare services for a healthy life.</p>
    <a href="#appointment">
        <button class="btn">Book Appointment</button>
    </a>
</div>

<section id="services">
    <h2>Our Services</h2>
    <div class="services">

        <div class="card">
            <h3>🩺 General Checkup</h3>
            <p>Regular health checkups and consultations.</p>
        </div>

        <div class="card">
            <h3>❤️ Cardiology</h3>
            <p>Heart care and cardiac treatments.</p>
        </div>

        <div class="card">
            <h3>🦷 Dental Care</h3>
            <p>Complete dental health services.</p>
        </div>

        <div class="card">
            <h3>🚑 Emergency</h3>
            <p>Emergency medical assistance.</p>
        </div>

    </div>
</section>

<section id="doctors">
    <h2>Our Doctors</h2>
    <div class="services">
        <div class="card">
            <h3>Dr. Rahul</h3>
            <p>General Physician</p>
        </div>

        <div class="card">
            <h3>Dr. Priya</h3>
            <p>Cardiologist</p>
        </div>

        <div class="card">
            <h3>Dr. Kumar</h3>
            <p>Dentist</p>
        </div>
    </div>
</section>

<section id="appointment">
    <h2>Book an Appointment</h2>

    <form>
        <input type="text" placeholder="Patient Name" required>

        <input type="email" placeholder="Email Address" required>

        <input type="tel" placeholder="Phone Number" required>

        <select required>
            <option value="">Select Department</option>
            <option>General Medicine</option>
            <option>Cardiology</option>
            <option>Dental</option>
        </select>

        <input type="date" required>

        <button type="submit" class="btn">
            Submit Appointment
        </button>
    </form>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: healthcare@gmail.com</p>
    <p>Phone: +91 9876543210</p>
    <p>Address: Main Road, India</p>
</section>

<footer>
    <p>© 2026 HealthCare Hospital. All Rights Reserved.</p>
</footer>

</body>
</html>
