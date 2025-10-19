<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vale Consult Ltd - Structural Engineering & Construction Consultancy</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Lato:wght@300;400;500;700&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #0f1419;
            --secondary: #1a2332;
            --accent: #ff6b35;
            --accent-alt: #00d4ff;
            --light: #f0f4f8;
            --text: #1a1a1a;
            --border: #e0e0e0;
        }

        body {
            font-family: 'Lato', sans-serif;
            line-height: 1.6;
            color: var(--text);
        }

        /* Header & Navigation */
        header {
            position: fixed;
            width: 100%;
            top: 0;
            background: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.08);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 5%;
            max-width: 1400px;
            margin: 0 auto;
            width: 100%;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
            letter-spacing: 1px;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 3rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 25px;
            height: 3px;
            background: var(--primary);
        }

        /* Hero Section */
        .hero {
            margin-top: 80px;
            background: linear-gradient(135deg, #0f1419 0%, #1a2332 50%, #ff6b35 100%);
            color: white;
            padding: 100px 5%;
            text-align: center;
            min-height: 500px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 20% 50%, rgba(0, 212, 255, 0.1) 0%, transparent 50%);
            pointer-events: none;
        }

        .hero-content {
            max-width: 900px;
            position: relative;
            z-index: 1;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin-bottom: 1.5rem;
            font-weight: 800;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            font-weight: 300;
            opacity: 0.95;
        }

        .cta-button {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 15px 40px;
            text-decoration: none;
            border-radius: 3px;
            font-weight: 600;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-size: 1rem;
            box-shadow: 0 5px 20px rgba(255, 107, 53, 0.4);
        }

        .cta-button:hover {
            background: #ff8555;
            transform: translateY(-2px);
            box-shadow: 0 15px 40px rgba(255, 107, 53, 0.6);
        }

        /* About Section */
        .about {
            padding: 100px 5%;
            background: var(--light);
        }

        .section-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            color: var(--primary);
            margin-bottom: 2rem;
            position: relative;
            display: inline-block;
            padding-bottom: 1rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 60px;
            height: 3px;
            background: var(--accent);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            margin-top: 3rem;
        }

        .about-text h3 {
            font-size: 1.5rem;
            color: var(--secondary);
            margin-bottom: 1rem;
        }

        .about-text p {
            margin-bottom: 1.5rem;
            font-size: 1rem;
            color: #555;
            line-height: 1.8;
        }

        .about-features {
            list-style: none;
            margin: 2rem 0;
        }

        .about-features li {
            padding: 0.8rem 0;
            padding-left: 30px;
            position: relative;
            color: #666;
        }

        .about-features li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--accent);
            font-weight: bold;
            font-size: 1.2rem;
        }

        .about-image {
            background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
            border-radius: 5px;
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            opacity: 0.9;
        }

        /* Services Section */
        .services {
            padding: 100px 5%;
            background: white;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .service-card {
            background: var(--light);
            padding: 2.5rem;
            border-radius: 5px;
            transition: all 0.3s ease;
            border-left: 4px solid var(--accent);
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: -50px;
            width: 150px;
            height: 150px;
            background: linear-gradient(135deg, var(--accent) 0%, var(--accent-alt) 100%);
            border-radius: 50%;
            opacity: 0.1;
            transition: all 0.3s ease;
        }

        .service-card:hover::before {
            right: -20px;
            opacity: 0.15;
        }

        .service-card:hover {
            box-shadow: 0 15px 40px rgba(255, 107, 53, 0.15);
            transform: translateY(-5px);
        }

        .service-card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .service-card p {
            color: #666;
            line-height: 1.7;
            font-size: 0.95rem;
        }

        /* Clients Section */
        .clients {
            padding: 100px 5%;
            background: var(--light);
        }

        .clients-intro {
            text-align: center;
            margin-bottom: 3rem;
        }

        .clients-intro p {
            font-size: 1.05rem;
            color: #555;
            max-width: 600px;
            margin: 0 auto;
        }

        .client-types {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .client-type {
            background: white;
            padding: 2rem;
            border-radius: 5px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
        }

        .client-type h3 {
            color: var(--secondary);
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }

        .client-type p {
            color: #666;
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact {
            padding: 100px 5%;
            background: white;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            margin-top: 3rem;
        }

        .contact-info h3 {
            color: var(--primary);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
        }

        .contact-item {
            margin-bottom: 2rem;
            padding-bottom: 2rem;
            border-bottom: 1px solid var(--border);
        }

        .contact-item:last-child {
            border-bottom: none;
        }

        .contact-item strong {
            color: var(--secondary);
            display: block;
            margin-bottom: 0.5rem;
        }

        .contact-item p {
            color: #666;
            margin: 0.3rem 0;
        }

        .contact-form {
            background: var(--light);
            padding: 2.5rem;
            border-radius: 5px;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--primary);
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--border);
            border-radius: 3px;
            font-family: 'Lato', sans-serif;
            font-size: 0.95rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: 0 0 5px rgba(212, 175, 55, 0.3);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .form-group button {
            background: var(--primary);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 3px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
            font-size: 1rem;
        }

        .form-group button:hover {
            background: var(--secondary);
            transform: translateY(-2px);
        }

        /* Footer */
        footer {
            background: var(--primary);
            color: white;
            padding: 3rem 5%;
            text-align: center;
        }

        footer p {
            margin: 0.5rem 0;
            opacity: 0.9;
        }

        footer a {
            color: var(--accent);
            text-decoration: none;
        }

        footer a:hover {
            text-decoration: underline;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                flex-direction: column;
                background: white;
                padding: 2rem;
                gap: 1rem;
                box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            }

            .nav-links.active {
                display: flex;
            }

            .mobile-menu {
                display: flex;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .about-content,
            .contact-content {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 2rem;
            }

            .about-image {
                min-height: 300px;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">Vale Consult</div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#clients">Clients</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="mobile-menu" id="mobileMenu">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Structural Engineering & Construction Consultancy</h1>
            <p>Vale Consult Ltd (VCL) is a boutique practice partnering with principal contractors, architects and private developers across the UK</p>
            <a href="#contact" class="cta-button">Get In Touch</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="section-container">
            <h2 class="section-title">About Vale Consult</h2>
            
            <div class="about-content">
                <div class="about-text">
                    <h3>Who We Are</h3>
                    <p>Vale Consult Ltd is a specialist structural engineering and construction consultancy practice dedicated to delivering exceptional results for our clients across the United Kingdom.</p>
                    
                    <p>With years of industry experience, we bring technical expertise, innovative solutions, and a collaborative approach to every project we undertake.</p>

                    <h3 style="margin-top: 2rem;">Why Choose Us</h3>
                    <ul class="about-features">
                        <li>Expert structural engineering solutions</li>
                        <li>Proven track record with leading contractors</li>
                        <li>Collaborative partnership approach</li>
                        <li>Comprehensive consultancy services</li>
                        <li>Nationwide coverage across the UK</li>
                        <li>Innovative design & problem-solving</li>
                    </ul>
                </div>

                <div class="about-image">
                    🏢
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="section-container">
            <h2 class="section-title">Our Services</h2>

            <div class="services-grid">
                <div class="service-card">
                    <h3>Structural Design</h3>
                    <p>Comprehensive structural design services for residential, commercial, and mixed-use developments. We create efficient, safe, and innovative solutions tailored to your project requirements.</p>
                </div>

                <div class="service-card">
                    <h3>Construction Support</h3>
                    <p>On-site technical support and supervision throughout the construction phase. Our team ensures adherence to design specifications and resolves challenges promptly.</p>
                </div>

                <div class="service-card">
                    <h3>Feasibility Studies</h3>
                    <p>In-depth feasibility analysis for new projects. We assess structural viability, identify potential challenges, and recommend optimal solutions early in the design process.</p>
                </div>

                <div class="service-card">
                    <h3>Refurbishment & Retrofit</h3>
                    <p>Expert consultation on existing structure modifications and upgrades. We deliver solutions for modernization while maintaining structural integrity and safety standards.</p>
                </div>

                <div class="service-card">
                    <h3>Project Management</h3>
                    <p>Coordinated project oversight from concept through completion. We liaise with all stakeholders to ensure seamless delivery and quality outcomes.</p>
                </div>

                <div class="service-card">
                    <h3>Technical Consultancy</h3>
                    <p>Specialist advice on complex structural challenges. We provide expert guidance on material selection, methodologies, and best practices for your specific project.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Clients Section -->
    <section class="clients" id="clients">
        <div class="section-container">
            <h2 class="section-title">Who We Work With</h2>
            
            <div class="clients-intro">
                <p>We partner with a diverse range of clients across the construction and development sectors, providing tailored consultancy solutions.</p>
            </div>

            <div class="client-types">
                <div class="client-type">
                    <h3>Principal Contractors</h3>
                    <p>Supporting major construction firms with structural expertise and on-site technical guidance throughout project delivery.</p>
                </div>

                <div class="client-type">
                    <h3>Architects</h3>
                    <p>Collaborating with design teams to integrate structural solutions seamlessly into architectural vision and specifications.</p>
                </div>

                <div class="client-type">
                    <h3>Private Developers</h3>
                    <p>Providing consultancy services for residential, commercial, and mixed-use developments from initial concept to completion.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="section-container">
            <h2 class="section-title">Get In Touch</h2>

            <div class="contact-content">
                <div class="contact-info">
                    <h3>Contact Details</h3>
                    
                    <div class="contact-item">
                        <strong>Address</strong>
                        <p>Vale Consult Ltd</p>
                        <p>Engineering House</p>
                        <p>London, UK</p>
                    </div>

                    <div class="contact-item">
                        <strong>Telephone</strong>
                        <p><a href="tel:+442071234567" style="color: inherit;">+44 (0) 207 123 4567</a></p>
                    </div>

                    <div class="contact-item">
                        <strong>Email</strong>
                        <p><a href="mailto:info@valeconsult.co.uk" style="color: inherit;">info@valeconsult.co.uk</a></p>
                    </div>

                    <div class="contact-item">
                        <strong>Office Hours</strong>
                        <p>Monday - Friday: 08:30 - 17:30</p>
                        <p>Saturday & Sunday: Closed</p>
                    </div>
                </div>

                <form class="contact-form" id="contactForm">
                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" name="name" required>
                    </div>

                    <div class="form-group">
                        <label for="email">Email Address *</label>
                        <input type="email" id="email" name="email" required>
                    </div>

                    <div class="form-group">
                        <label for="subject">Subject *</label>
                        <input type="text" id="subject" name="subject" required>
                    </div>

                    <div class="form-group">
                        <label for="message">Message *</label>
                        <textarea id="message" name="message" required></textarea>
                    </div>

                    <div class="form-group">
                        <button type="submit">Send Message</button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 Vale Consult Ltd. All rights reserved.</p>
        <p>Structural Engineering & Construction Consultancy | Serving the UK</p>
        <p>Design & Development | <a href="#top">Back to Top</a></p>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenu = document.getElementById('mobileMenu');
        const navLinks = document.getElementById('navLinks');

        mobileMenu.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Close mobile menu when a link is clicked
        navLinks.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // Form submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your message. We will get back to you shortly.');
            this.reset();
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html>
