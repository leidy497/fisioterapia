# fisioterapia
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Centro de Fisioterapia y Rehabilitación</title>
    <style>
        /* Estilos Generales */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f8f9;
            color: #333;
            line-height: 1.6;
        }

        /* Encabezado y Navegación */
        header {
            background: linear-gradient(135deg, #2a9d8f, #264653);
            color: white;
            padding: 2rem 1rem;
            text-align: center;
        }

        header h1 {
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
        }

        nav {
            background-color: #264653;
            padding: 1rem;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: white;
            text-decoration: none;
            padding: 0.8rem 1.5rem;
            margin: 0 0.3rem;
            font-weight: 500;
            transition: background 0.3s;
            border-radius: 5px;
        }

        nav a:hover {
            background-color: #2a9d8f;
        }

        /* Contenedor Principal */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem 1rem;
        }

        section {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            padding: 2rem;
            margin-bottom: 2.5rem;
        }

        section h2 {
            color: #2a9d8f;
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
            border-bottom: 2px solid #e9c46a;
            padding-bottom: 0.5rem;
        }

        /* Sección: Qué Hacemos */
        .contenido-flex {
            display: flex;
            align-items: center;
            gap: 2rem;
            flex-wrap: wrap;
        }

        .imagen-seccion {
            flex: 1 1 300px;
        }

        .imagen-seccion img {
            width: 100%;
            height: auto;
            border-radius: 10px;
            box-shadow: 0 3px 8px rgba(0,0,0,0.1);
        }

        .texto-seccion {
            flex: 2 1 400px;
        }

        /* Sección: Qué Ofrecemos (Servicios) */
        .servicios-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-top: 1.5rem;
        }

        .servicio-card {
            background-color: #f8f9fa;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 3px 6px rgba(0,0,0,0.06);
            transition: transform 0.3s ease;
        }

        .servicio-card:hover {
            transform: translateY(-5px);
        }

        .servicio-card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .servicio-card h3 {
            color: #264653;
            padding: 1rem 1rem 0.5rem 1rem;
            font-size: 1.2rem;
        }

        .servicio-card p {
            padding: 0 1rem 1.5rem 1rem;
            font-size: 0.95rem;
        }

        /* Sección: Contáctanos */
        .contacto-contenido {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
        }

        .datos-contacto, .formulario-contacto {
            flex: 1 1 350px;
        }

        .datos-contacto p {
            margin-bottom: 0.8rem;
            font-size: 1rem;
        }

        .datos-contacto strong {
            color: #2a9d8f;
        }

        /* Estilos del Formulario */
        form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        form label {
            font-weight: 500;
            color: #264653;
        }

        form input, form textarea {
            padding: 0.8rem;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 1rem;
        }

        form button {
            background-color: #2a9d8f;
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 6px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: background 0.3s;
            margin-top: 0.5rem;
        }

        form button:hover {
            background-color: #21867a;
        }

        /* Pie de Página */
        footer {
            background-color: #264653;
            color: white;
            text-align: center;
            padding: 1.5rem;
            margin-top: 2rem;
        }

        /* Responsividad extra */
        @media (max-width: 768px) {
            header h1 {
                font-size: 1.7rem;
            }
            nav a {
                padding: 0.6rem 0.8rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>

    <!-- Encabezado Principal -->
    <header>
        <h1>Centro de Fisioterapia y Bienestar</h1>
        <p>Recupera tu movimiento, mejora tu calidad de vida</p>
    </header>

    <!-- Barra de Navegación -->
    <nav>
        <a href="#que-hacemos">Qué Hacemos</a>
        <a href="#que-ofrecemos">Qué Ofrecemos</a>
        <a href="#contactanos">Contáctanos</a>
    </nav>

    <!-- Contenido Principal -->
    <div class="container">

        <!-- Sección: Qué Hacemos -->
        <section id="que-hacemos">
            <h2>¿Qué Hacemos?</h2>
            <div class="contenido-flex">
                <div class="imagen-seccion">
                    <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Fisioterapeuta realizando una evaluación y tratamiento a un paciente">
                </div>
                <div class="texto-seccion">
                    <p>En nuestro centro nos dedicamos al estudio, prevención, evaluación, diagnóstico y tratamiento de las lesiones, enfermedades y disfunciones que afectan el movimiento corporal y la funcionalidad de las personas. Trabajamos para aliviar el dolor, recuperar la movilidad perdida y mejorar tu estado físico general.</p>
                    <p>Contamos con un equipo de profesionales altamente cualificados que diseñan planes de tratamiento personalizados, adaptados a tus necesidades específicas, ya sea tras una lesión deportiva, una cirugía, dolores crónicos o procesos degenerativos. Nuestro objetivo es que vuelvas a disfrutar de tu cuerpo y de tus actividades diarias al máximo rendimiento.</p>
                </div>
            </div>
        </section>

        <!-- Sección: Qué Ofrecemos -->
        <section id="que-ofrecemos">
            <h2>¿Qué Ofrecemos?</h2>
            <p>Disponemos de una amplia variedad de técnicas y terapias modernas para abordar cualquier problema de salud musculoesquelética. Estos son nuestros principales servicios:</p>
            
            <div class="servicios-grid">
                <!-- Servicio 1 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1516549842438-4e92b4f91313?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Terapia manual y movilización articular">
                    <h3>Terapia Manual</h3>
                    <p>Técnicas prácticas de movilización, manipulación y masaje terapéutico para tratar dolores musculares, articulares y mejorar la circulación y elasticidad de los tejidos.</p>
                </div>

                <!-- Servicio 2 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1530026405058-d4c2fa24c792?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Ejercicios de rehabilitación y recuperación funcional">
                    <h3>Rehabilitación Física</h3>
                    <p>Programas de ejercicios terapéuticos progresivos diseñados para recuperar fuerza, resistencia, coordinación y rango de movimiento tras cirugías, fracturas o lesiones deportivas.</p>
                </div>

                <!-- Servicio 3 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1581091226825-a6a2a5a81538?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Uso de equipos de electroterapia y ultrasonido">
                    <h3>Electroterapia y Ondas</h3>
                    <p>Utilización de tecnología avanzada como ultrasonidos, ondas de choque, corrientes terapéuticas y láser para acelerar la curación, reducir la inflamación y aliviar el dolor agudo o crónico.</p>
                </div>

                <!-- Servicio 4 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Fisioterapia neurológica y estimulación">
                    <h3>Fisioterapia Neurológica</h3>
                    <p>Tratamiento especializado para pacientes con enfermedades o lesiones del sistema nervioso (como ictus, esclerosis, parkinson), enfocado en recuperar autonomía, equilibrio y control motor.</p>
                </div>

                <!-- Servicio 5 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1556228453-efd6c1ff04f6?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Punción seca y tratamiento de puntos gatillo">
                    <h3>Punción Seca y Miofascial</h3>
                    <p>Técnicas precisas para liberar tensión muscular, tratar puntos gatillo y eliminar contracturas profundas que causan dolor referido y limitación de movimiento.</p>
                </div>

                <!-- Servicio 6 -->
                <div class="servicio-card">
                    <img src="https://images.unsplash.com/photo-1560179707-f69f3f460d1e?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Valoración y prevención de lesiones">
                    <h3>Prevención y Valoración</h3>
                    <p>Evaluaciones posturales, estudios de la marcha y planes de prevención para evitar lesiones en deportistas, trabajadores o personas con riesgo por su actividad diaria.</p>
                </div>
            </div>
        </section>

        <!-- Sección: Contáctanos -->
        <section id="contactanos">
            <h2>Contáctanos</h2>
            <div class="contacto-contenido">
                <div class="datos-contacto">
                    <p>¿Tienes alguna duda, quieres pedir cita o necesitas más información? Estamos aquí para ayudarte. No dudes en escribirnos o visitarnos.</p>
                    
                    <p><strong>📍 Dirección:</strong> Calle Saludable #456, Zona Centro, Oruro, Bolivia</p>
                    <p><strong>📞 Teléfono / WhatsApp:</strong> +591 70000000</p>
                    <p><strong>✉️ Correo Electrónico:</strong> info@fisioterapiabienestar.com</p>
                    <p><strong>⏰ Horario de Atención:</strong><br>
                    Lunes a Viernes: 7:30 AM - 12:30 PM y 14:30 PM - 19:00 PM<br>
                    Sábados: 8:00 AM - 13:00 PM<br>
                    Domingos y Feriados: Cerrado</p>
                </div>

                <div class="formulario-contacto">
                    <form action="#" method="POST">
                        <label for="nombre">Nombre Completo:</label>
                        <input type="text" id="nombre" name="nombre" required placeholder="Tu nombre aquí">

                        <label for="correo">Correo Electrónico:</label>
                        <input type="email" id="correo" name="correo" required placeholder="tucorreo@ejemplo.com">

                        <label for="telefono">Teléfono:</label>
                        <input type="tel" id="telefono" name="telefono" placeholder="Opcional: tu número de contacto">

                        <label for="mensaje">Mensaje o Consulta:</label>
                        <textarea id="mensaje" name="mensaje" rows="5" required placeholder="Escribe aquí lo que necesitas saber o el motivo de tu consulta..."></textarea>

                        <button type="submit">Enviar Mensaje</button>
                    </form>
                </div>
            </div>
        </section>

    </div>

    <!-- Pie de Página -->
    <footer>
        <p>&copy; 2026 Centro de Fisioterapia y Bienestar. Todos los derechos reservados.</p>
    </footer>

</body>
</html>
