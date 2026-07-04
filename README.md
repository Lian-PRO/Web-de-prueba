<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Café Aroma | La mejor experiencia cafetera</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        /* ===== RESET Y VARIABLES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --color-primario: #3e2723;
            --color-secundario: #6f4e37;
            --color-acento: #d4a574;
            --color-crema: #f5e6d3;
            --color-texto: #2c1810;
            --color-blanco: #fff;
            --fuente-titulo: 'Playfair Display', serif;
            --fuente-texto: 'Poppins', sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--fuente-texto);
            color: var(--color-texto);
            background: var(--color-crema);
            overflow-x: hidden;
        }

        /* ===== NAVEGACIÓN ===== */
        nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px 60px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            transition: all 0.4s ease;
        }

        nav.scrolled {
            background: rgba(62, 39, 35, 0.95);
            backdrop-filter: blur(10px);
            padding: 15px 60px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.2);
        }

        .logo {
            font-family: var(--fuente-titulo);
            font-size: 28px;
            font-weight: 900;
            color: var(--color-blanco);
            letter-spacing: 2px;
        }

        .logo span {
            color: var(--color-acento);
        }

        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        .nav-links a {
            color: var(--color-blanco);
            text-decoration: none;
            font-weight: 400;
            font-size: 15px;
            letter-spacing: 1px;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--color-acento);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--color-acento);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 28px;
            cursor: pointer;
        }

        /* ===== HERO CON VIDEO ===== */
        .hero {
            position: relative;
            height: 100vh;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero video {
            position: absolute;
            top: 50%;
            left: 50%;
            min-width: 100%;
            min-height: 100%;
            transform: translate(-50%, -50%);
            object-fit: cover;
            z-index: 1;
        }

        .hero::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, rgba(62,39,35,0.75), rgba(44,24,16,0.85));
            z-index: 2;
        }

        .hero-content {
            position: relative;
            z-index: 3;
            max-width: 900px;
            padding: 0 20px;
            animation: fadeInUp 1.5s ease;
        }

        .hero-content h1 {
            font-family: var(--fuente-titulo);
            font-size: clamp(2.5rem, 6vw, 5.5rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 20px;
            text-shadow: 2px 2px 20px rgba(0,0,0,0.5);
        }

        .hero-content h1 span {
            color: var(--color-acento);
            font-style: italic;
        }

        .hero-content p {
            font-size: clamp(1rem, 1.5vw, 1.3rem);
            margin-bottom: 40px;
            font-weight: 300;
            letter-spacing: 1px;
        }

        .btn {
            display: inline-block;
            padding: 16px 40px;
            background: var(--color-acento);
            color: var(--color-primario);
            text-decoration: none;
            font-weight: 600;
            letter-spacing: 2px;
            text-transform: uppercase;
            font-size: 14px;
            border-radius: 50px;
            transition: all 0.4s ease;
            border: 2px solid var(--color-acento);
            cursor: pointer;
        }

        .btn:hover {
            background: transparent;
            color: var(--color-acento);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(212, 165, 116, 0.4);
        }

        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 3;
            color: white;
            font-size: 12px;
            letter-spacing: 3px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(10px); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* ===== SECCIONES GENERALES ===== */
        section {
            padding: 100px 60px;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h2 {
            font-family: var(--fuente-titulo);
            font-size: clamp(2rem, 4vw, 3.5rem);
            color: var(--color-primario);
            margin-bottom: 15px;
        }

        .section-title p {
            color: var(--color-secundario);
            font-size: 16px;
            letter-spacing: 3px;
            text-transform: uppercase;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 3px;
            background: var(--color-acento);
            margin: 20px auto 0;
        }

        /* ===== SOBRE NOSOTROS ===== */
        .about {
            background: var(--color-blanco);
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
            max-width: 1400px;
            margin: 0 auto;
        }

        .about-image {
            position: relative;
            height: 500px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }

        .about-image video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .about-text h2 {
            font-family: var(--fuente-titulo);
            font-size: 2.8rem;
            color: var(--color-primario);
            margin-bottom: 20px;
        }

        .about-text p {
            color: var(--color-secundario);
            line-height: 1.8;
            margin-bottom: 20px;
            font-size: 16px;
        }

        /* ===== MENÚ ===== */
        .menu {
            background: var(--color-crema);
            max-width: 1400px;
            margin: 0 auto;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .menu-card {
            background: var(--color-blanco);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.4s ease;
            opacity: 0;
            transform: translateY(30px);
        }

        .menu-card.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .menu-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        .menu-card-image {
            height: 220px;
            overflow: hidden;
            position: relative;
        }

        .menu-card-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .menu-card:hover .menu-card-image img {
            transform: scale(1.1);
        }

        .menu-card-content {
            padding: 25px;
        }

        .menu-card-content h3 {
            font-family: var(--fuente-titulo);
            font-size: 1.6rem;
            color: var(--color-primario);
            margin-bottom: 10px;
        }

        .menu-card-content p {
            color: var(--color-secundario);
            font-size: 14px;
            line-height: 1.6;
        }

        /* ===== GALERÍA ===== */
        .gallery {
            background: var(--color-primario);
            color: var(--color-blanco);
        }

        .gallery .section-title h2 {
            color: var(--color-blanco);
        }

        .gallery .section-title p {
            color: var(--color-acento);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            height: 300px;
            border-radius: 10px;
            overflow: hidden;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .gallery-item::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(62,39,35,0.8), transparent);
            opacity: 0;
            transition: opacity 0.4s;
        }

        .gallery-item:hover img {
            transform: scale(1.15);
        }

        .gallery-item:hover::after {
            opacity: 1;
        }

        /* ===== CONTACTO ===== */
        .contact {
            background: var(--color-blanco);
            max-width: 1400px;
            margin: 0 auto;
        }

        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            margin-top: 40px;
        }

        .contact-info {
            background: var(--color-primario);
            color: var(--color-blanco);
            padding: 50px;
            border-radius: 15px;
        }

        .contact-info h3 {
            font-family: var(--fuente-titulo);
            font-size: 2rem;
            margin-bottom: 30px;
            color: var(--color-acento);
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-bottom: 25px;
            padding: 15px;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
            transition: all 0.3s;
        }

        .contact-item:hover {
            background: rgba(212, 165, 116, 0.15);
            transform: translateX(10px);
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: var(--color-acento);
            color: var(--color-primario);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .contact-item h4 {
            font-size: 14px;
            color: var(--color-acento);
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .contact-item p, .contact-item a {
            color: var(--color-blanco);
            text-decoration: none;
            font-size: 16px;
        }

        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .contact-form input,
        .contact-form textarea {
            padding: 15px 20px;
            border: 2px solid #e0d5c7;
            border-radius: 10px;
            font-family: var(--fuente-texto);
            font-size: 15px;
            background: var(--color-crema);
            transition: all 0.3s;
        }

        .contact-form input:focus,
        .contact-form textarea:focus {
            outline: none;
            border-color: var(--color-acento);
            background: var(--color-blanco);
        }

        .contact-form textarea {
            min-height: 150px;
            resize: vertical;
        }

        /* ===== FOOTER ===== */
        footer {
            background: var(--color-primario);
            color: var(--color-blanco);
            text-align: center;
            padding: 40px 20px;
        }

        footer p {
            font-size: 14px;
            letter-spacing: 1px;
        }

        footer .logo {
            margin-bottom: 15px;
            font-size: 24px;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 900px) {
            nav {
                padding: 15px 25px;
            }
            nav.scrolled {
                padding: 10px 25px;
            }
            .nav-links {
                position: fixed;
                top: 0;
                right: -100%;
                height: 100vh;
                width: 70%;
                background: var(--color-primario);
                flex-direction: column;
                justify-content: center;
                align-items: center;
                transition: right 0.4s;
            }
            .nav-links.active {
                right: 0;
            }
            .menu-toggle {
                display: block;
                z-index: 1001;
            }
            section {
                padding: 60px 25px;
            }
            .about {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            .about-image {
                height: 350px;
            }
            .contact-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- ===== NAVEGACIÓN ===== -->
    <nav id="navbar">
        <div class="logo">Café <span>Aroma</span></div>
        <ul class="nav-links" id="navLinks">
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#nosotros">Nosotros</a></li>
            <li><a href="#menu">Menú</a></li>
            <li><a href="#galeria">Galería</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
        <button class="menu-toggle" id="menuToggle">☰</button>
    </nav>

    <!-- ===== HERO CON VIDEO ===== -->
    <section class="hero" id="inicio">
        <video autoplay muted loop playsinline>
            <source src="https://cdn.pixabay.com/video/2020/07/30/45349-445018610_large.mp4" type="video/mp4">
        </video>
        <div class="hero-content">
            <h1>El arte del <span>café</span><br>en cada taza</h1>
            <p>Donde cada grano cuenta una historia y cada sorbo es una experiencia única</p>
            <a href="#menu" class="btn">Descubre nuestro menú</a>
        </div>
        <div class="scroll-indicator">DESLIZA ↓</div>
    </section>

    <!-- ===== SOBRE NOSOTROS ===== -->
    <section class="about" id="nosotros">
        <div class="about-image">
            <video autoplay muted loop playsinline>
                <source src="https://cdn.pixabay.com/video/2022/11/16/139411-771700643_large.mp4" type="video/mp4">
            </video>
        </div>
        <div class="about-text">
            <p style="color: var(--color-acento); letter-spacing: 3px; text-transform: uppercase; font-size: 14px; margin-bottom: 10px;">Nuestra Historia</p>
            <h2>Pasión por el café desde el primer grano</h2>
            <p>En Café Aroma creemos que una buena taza de café es mucho más que una bebida: es un momento, un ritual, una conexión. Desde nuestros inicios, nos hemos dedicado a seleccionar los mejores granos de las regiones más prestigiosas del mundo.</p>
            <p>Nuestros baristas son verdaderos artesanos, formados para extraer lo mejor de cada variedad. Cada taza que servimos es el resultado de años de experiencia, dedicación y un amor genuino por el café de especialidad.</p>
            <a href="#contacto" class="btn" style="margin-top: 20px;">Visítanos</a>
        </div>
    </section>

    <!-- ===== MENÚ ===== -->
    <section class="menu" id="menu">
        <div class="section-title">
            <p>Nuestra Carta</p>
            <h2>Menú Especial</h2>
        </div>
        <div class="menu-grid">
            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=600" alt="Espresso">
                </div>
                <div class="menu-card-content">
                    <h3>Espresso Clásico</h3>
                    <p>Intenso y aromático, preparado con granos seleccionados de origen único. La esencia pura del café.</p>
                </div>
            </div>

            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=600" alt="Cappuccino">
                </div>
                <div class="menu-card-content">
                    <h3>Cappuccino Artesanal</h3>
                    <p>Espresso perfecto coronado con una cremosa espuma de leche y arte latte elaborado a mano.</p>
                </div>
            </div>

            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=600" alt="Latte">
                </div>
                <div class="menu-card-content">
                    <h3>Latte de la Casa</h3>
                    <p>Suave y equilibrado, con notas de caramelo y un toque especial de nuestra receta secreta.</p>
                </div>
            </div>

            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1578374173703-7e5b5ef84d1c?w=600" alt="Mocha">
                </div>
                <div class="menu-card-content">
                    <h3>Mocha Premium</h3>
                    <p>La combinación perfecta de espresso, chocolate belga y leche vaporizada. Un placer irresistible.</p>
                </div>
            </div>

            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1497935586351-b67a49e012bf?w=600" alt="Cold Brew">
                </div>
                <div class="menu-card-content">
                    <h3>Cold Brew Especial</h3>
                    <p>Infusionado en frío durante 18 horas para un sabor suave, refrescante y lleno de matices.</p>
                </div>
            </div>

            <div class="menu-card">
                <div class="menu-card-image">
                    <img src="https://images.unsplash.com/photo-1555507036-ab1f4038808a?w=600" alt="Pastelería">
                </div>
                <div class="menu-card-content">
                    <h3>Pastelería Artesanal</h3>
                    <p>Croissants, tortas y dulces hechos cada mañana en nuestro obrador. El acompañante perfecto.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== GALERÍA ===== -->
    <section class="gallery" id="galeria">
        <div class="section-title">
            <p>Nuestro Espacio</p>
            <h2>Galería</h2>
        </div>
        <div class="gallery-grid">
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?w=600" alt="Cafetería 1"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=600" alt="Cafetería 2"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=600" alt="Cafetería 3"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1559305616-3f99cd43e353?w=600" alt="Cafetería 4"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1453614512568-c4024d13c247?w=600" alt="Cafetería 5"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1521017432531-fbd92d768814?w=600" alt="Cafetería 6"></div>
        </div>
    </section>

    <!-- ===== CONTACTO ===== -->
    <section class="contact" id="contacto">
        <div class="section-title">
            <p>Estamos para ti</p>
            <h2>Contáctanos</h2>
        </div>
        <div class="contact-container">
            <div class="contact-info">
                <h3>Información de contacto</h3>
                
                <div class="contact-item">
                    <div class="contact-icon">📞</div>
                    <div>
                        <h4>Teléfono</h4>
                        <a href="tel:+5356487239">+53 56487239</a>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">📍</div>
                    <div>
                        <h4>Dirección</h4>
                        <p>Calle Principal #123, Ciudad</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">🕐</div>
                    <div>
                        <h4>Horario</h4>
                        <p>Lun - Dom: 7:00 AM - 10:00 PM</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-icon">✉️</div>
                    <div>
                        <h4>Email</h4>
                        <a href="mailto:info@cafearoma.com">info@cafearoma.com</a>
                    </div>
                </div>
            </div>

            <form class="contact-form" onsubmit="enviarFormulario(event)">
                <input type="text" placeholder="Tu nombre" required>
                <input type="email" placeholder="Tu correo electrónico" required>
                <input type="tel" placeholder="Tu teléfono">
                <textarea placeholder="Tu mensaje..." required></textarea>
                <button type="submit" class="btn">Enviar mensaje</button>
            </form>
        </div>
    </section>

    <!-- ===== FOOTER ===== -->
    <footer>
        <div class="logo">Café <span>Aroma</span></div>
        <p>© 2026 Café Aroma · Todos los derechos reservados</p>
    </footer>

    <!-- ===== JAVASCRIPT ===== -->
    <script>
        // Navegación con scroll
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Menú móvil
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');
        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('active');
            menuToggle.textContent = navLinks.classList.contains('active') ? '✕' : '☰';
        });

        // Cerrar menú al hacer click en un enlace
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
                menuToggle.textContent = '☰';
            });
        });

        // Animación de aparición al hacer scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.menu-card').forEach(card => {
            observer.observe(card);
        });

        // Envío de formulario
        function enviarFormulario(e) {
            e.preventDefault();
            alert('¡Gracias por tu mensaje! Te contactaremos pronto ☕');
            e.target.reset();
        }
    </script>
</body>
</html>
