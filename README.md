<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Michael Bodyke | Criminal Defense Attorney</title>
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Merriweather:wght@400;700&family=Roboto:wght@400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.8;
            background-color: #1c1c1c;
            color: #f0f0f0;
        }

        a {
            text-decoration: none;
            color: #c9a14b;
            transition: color 0.3s;
        }

        a:hover {
            color: #ffd700;
        }

        /* Header */
        header {
            background-color: #0b2545;
            padding: 25px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 6px rgba(0,0,0,0.3);
        }

        .name-container {
            position: relative;
            display: inline-block;
        }

        .name-accent {
            display: block;
            width: 60px;
            height: 4px;
            background-color: #c9a14b;
            border-radius: 2px;
            margin-bottom: 6px;
        }

        .name-container h1 {
            position: relative;
            color: #c9a14b;
            font-family: 'Merriweather', serif;
            font-size: 30px;
            padding: 4px 12px;
            border-radius: 8px;
            background: rgba(255, 215, 0, 0.05);
        }

        /* Navigation */
        nav {
            display: flex;
            gap: 30px;
        }

        /* Hamburger Icon */
        .hamburger {
            display: none;
            flex-direction: column;
            justify-content: space-between;
            width: 25px;
            height: 18px;
            cursor: pointer;
        }

        .hamburger div {
            height: 3px;
            background-color: #c9a14b;
            border-radius: 2px;
        }

        /* Mobile Menu */
        @media (max-width: 768px) {
            nav {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 75px;
                right: 20px;
                background-color: #0b2545;
                padding: 20px;
                border-radius: 8px;
                box-shadow: 0 4px 12px rgba(0,0,0,0.4);
            }

            nav.show {
                display: flex;
            }

            .hamburger {
                display: flex;
            }
        }

        /* Hero Section */
        .hero {
            position: relative;
            background: linear-gradient(135deg, #0b2545, #1c1c1c);
            color: #f0f0f0;
            text-align: center;
            padding: 140px 20px;
            overflow: hidden;
        }

        .hero::after {
            content: "";
            position: absolute;
            top:0; left:0; right:0; bottom:0;
            background: url('https://images.unsplash.com/photo-1599058917217-76db1ec63163?auto=format&fit=crop&w=1650&q=80') no-repeat center center;
            background-size: cover;
            opacity: 0.1;
            z-index: 0;
        }

        .hero h2, .hero p {
            position: relative;
            z-index: 1;
        }

        .hero h2 {
            font-family: 'Merriweather', serif;
            font-size: 44px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            max-width: 650px;
            margin: 0 auto;
        }

        /* Sections */
        section {
            padding: 100px 20px;
            max-width: 1000px;
            margin: auto;
        }

        section h2 {
            font-family: 'Merriweather', serif;
            font-size: 36px;
            color: #c9a14b;
            margin-bottom: 40px;
            text-align: center;
        }

        section p {
            font-size: 19px;
            text-align: center;
            margin-bottom: 25px;
        }

        /* About Section */
        .about-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
        }

        .about-container img {
            width: 220px;
            height: 220px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid #c9a14b;
        }

        /* Testimonials */
        .testimonials {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 35px;
        }

        .testimonial {
            background: linear-gradient(135deg, #111, #222);
            padding: 28px;
            border-radius: 14px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.4);
            transition: transform 0.3s;
        }

        .testimonial:hover {
            transform: translateY(-5px);
        }

        .testimonial p {
            font-style: italic;
            margin-bottom: 15px;
        }

        .testimonial h4 {
            color: #c9a14b;
            font-weight: 700;
        }

        /* Contact Form */
        .contact-form {
            display: flex;
            flex-direction: column;
            max-width: 520px;
            margin: auto;
            gap: 18px;
        }

        .contact-form input,
        .contact-form textarea {
            padding: 16px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
        }

        .contact-form button {
            padding: 18px;
            background-color: #c9a14b;
            border: none;
            font-weight: 700;
            font-size: 16px;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
        }

        .contact-form button:hover {
            background-color: #b8972c;
            transform: translateY(-2px);
        }

        footer {
            background-color: #0b2545;
            color: #f0f0f0;
            text-align: center;
            padding: 30px;
        }

        html {
            scroll-behavior: smooth;
        }

        @media (min-width: 768px) {
            .about-container {
                flex-direction: row;
                text-align: left;
            }

            .about-container p {
                max-width: 600px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="name-container">
            <span class="name-accent"></span>
            <h1>Michael Bodyke</h1>
        </div>
        <div class="nav-wrapper">
            <div class="hamburger" id="hamburger">
                <div></div>
                <div></div>
                <div></div>
            </div>
            <nav id="nav-links">
                <a href="#home">Home</a>
                <a href="#about">About</a>
                <a href="#testimonials">Testimonials</a>
                <a href="#contact">Contact</a>
            </nav>
        </div>
    </header>

    <section id="home" class="hero">
        <h2>Criminal Defense Attorney</h2>
        <p>Dedicated to protecting your rights and achieving the best possible outcome for every client.</p>
    </section>

    <section id="about">
        <h2>About Michael</h2>
        <div class="about-container">
            <img src="https://via.placeholder.com/220" alt="Michael Bodyke">
            <p>
                Hi, I’m Michael Bodyke. As a criminal defense attorney, I know that being involved in the legal system can be one of the most stressful and uncertain experiences someone can face. That’s why I approach every case not just as a legal matter, but as a deeply personal responsibility.
                <br><br>
                I genuinely care about <strong>what happens to each person I represent</strong>. Every decision I make, every strategy I plan, and every conversation I have is focused on protecting my clients’ rights and achieving the best possible outcome for their future. I stay in constant communication, explaining every step clearly, so my clients never feel lost or alone in the process.
                <br><br>
                I bring <strong>full dedication, focus, and heart to every case</strong>, because defending someone’s rights isn’t just a job—it’s a responsibility to a person’s life, reputation, and peace of mind. My clients aren’t just cases; they are people whose lives I am deeply committed to protecting.
            </p>
        </div>
    </section>

    <section id="testimonials">
        <h2>Testimonials</h2>
        <div class="testimonials">
            <div class="testimonial">
                <p>"Michael was there for me every step of the way. He explained everything clearly and got me a great result."</p>
                <h4>- Client Name</h4>
            </div>
            <div class="testimonial">
                <p>"Caring, professional, and always responsive. I highly recommend Michael for anyone needing criminal defense."</p>
                <h4>- Client Name</h4>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Me</h2>
        <form class="contact-form">
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea rows="5" placeholder="Your Message" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </section>

    <footer>
        &copy; 2025 Michael Bodyke | Criminal Defense Attorney
    </footer>

    <script>
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('nav-links');

        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('show');
        });
    </script>

</body>
</html>
