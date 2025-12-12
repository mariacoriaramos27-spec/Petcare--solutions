<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PetCare Solutions - Cuidado Profesional para Mascotas</title>
    <style>
        /* Estilos generales */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            line-height: 1.6;
            color: #333;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header y navegación */
        header {
            background: #4CAF50;
            color: white;
            padding: 1rem 0;
            border-radius: 0 0 10px 10px;
            margin-bottom: 2rem;
        }
        
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.5rem;
            font-weight: bold;
        }
        
        .logo span {
            color: #FFD700;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            margin-left: 1.5rem;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background 0.3s;
        }
        
        nav a:hover {
            background: rgba(255, 255, 255, 0.2);
        }
        
        /* Sección principal */
        .hero {
            background: linear-gradient(rgba(76, 175, 80, 0.1), rgba(76, 175, 80, 0.05));
            padding: 3rem 2rem;
            border-radius: 10px;
            text-align: center;
            margin-bottom: 3rem;
        }
        
        .hero h1 {
            color: #2E7D32;
            margin-bottom: 1rem;
            font-size: 2.5rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: #555;
            max-width: 800px;
            margin: 0 auto 2rem;
        }
        
        /* Sección de servicios */
        .servicios {
            margin-bottom: 3rem;
        }
        
        .servicios h2 {
            text-align: center;
            color: #2E7D32;
            margin-bottom: 2rem;
            font-size: 2rem;
        }
        
        .servicios-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }
        
        .servicio-card {
            background: white;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 1.5rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .servicio-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .servicio-card h3 {
            color: #4CAF50;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .servicio-card ul {
            list-style: none;
            padding-left: 0;
        }
        
        .servicio-card li {
            padding: 5px 0;
            border-bottom: 1px solid #eee;
        }
        
        .servicio-card li:last-child {
            border-bottom: none;
        }
        
        /* Sección chatbot */
        .chatbot-section {
            background: #E8F5E9;
            padding: 2.5rem;
            border-radius: 10px;
            margin-bottom: 3rem;
        }
        
        .chatbot-section h2 {
            color: #2E7D32;
            margin-bottom: 1.5rem;
            text-align: center;
        }
        
        .chatbot-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
        }
        
        .chatbot-info {
            flex: 1;
            min-width: 300px;
        }
        
        .chatbot-info h3 {
            color: #388E3C;
            margin-bottom: 1rem;
        }
        
        .chatbot-features {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            margin: 1.5rem 0;
        }
        
        .feature {
            display: flex;
            align-items: center;
            margin-bottom: 1rem;
            gap: 10px;
        }
        
        .feature i {
            color: #4CAF50;
        }
        
        .chatbot-demo {
            flex: 1;
            min-width: 300px;
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .chat-header {
            background: #4CAF50;
            color: white;
            padding: 1rem;
            border-radius: 8px 8px 0 0;
            margin: -1.5rem -1.5rem 1rem -1.5rem;
        }
        
        .chat-messages {
            height: 200px;
            overflow-y: auto;
            border: 1px solid #ddd;
            border-radius: 5px;
            padding: 1rem;
            margin-bottom: 1rem;
        }
        
        .message {
            margin-bottom: 1rem;
            padding: 0.5rem;
            border-radius: 5px;
        }
        
        .bot {
            background: #E8F5E9;
        }
        
        .user {
            background: #E3F2FD;
            margin-left: 20%;
        }
        
        /* Formulario */
        .formulario-section {
            background: #F5F5F5;
            padding: 2.5rem;
            border-radius: 10px;
            margin-bottom: 3rem;
        }
        
        .formulario-section h2 {
            color: #2E7D32;
            text-align: center;
            margin-bottom: 1.5rem;
        }
        
        form {
            max-width: 600px;
            margin: 0 auto;
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        label {
            display: block;
            margin-bottom: 0.5rem;
            color: #555;
            font-weight: bold;
        }
        
        input, select, textarea {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #4CAF50;
            box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
        }
        
        .form-row {
            display: flex;
            gap: 1rem;
        }
        
        .form-row .form-group {
            flex: 1;
        }
        
        button {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 5px;
            font-size: 1.1rem;
            cursor: pointer;
            width: 100%;
            transition: background 0.3s;
        }
        
        button:hover {
            background: #388E3C;
        }
        
        /* Footer */
        footer {
            background: #333;
            color: white;
            padding: 2rem;
            border-radius: 10px 10px 0 0;
            text-align: center;
            margin-top: 2rem;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-bottom: 1.5rem;
        }
        
        .footer-section {
            flex: 1;
            min-width: 200px;
            margin: 1rem;
        }
        
        .footer-section h3 {
            color: #4CAF50;
            margin-bottom: 1rem;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                text-align: center;
            }
            
            nav {
                margin-top: 1rem;
            }
            
            nav a {
                margin: 0 0.5rem;
            }
            
            .form-row {
                flex-direction: column;
                gap: 0;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <!-- Header -->
    <header>
        <div class="navbar">
            <div class="logo">
                <i class="fas fa-paw"></i>
                <h1>PetCare<span>Solutions</span></h1>
            </div>
            <nav>
                <a href="#inicio">Inicio</a>
                <a href="#servicios">Servicios</a>
                <a href="#chatbot">Chatbot</a>
                <a href="#contacto">Contacto</a>
            </nav>
        </div>
    </header>

    <!-- Sección de inicio -->
    <section class="hero" id="inicio">
        <h1>Cuidado Profesional para tu Mascota</h1>
        <p>En PetCare Solutions ofrecemos los mejores servicios para el bienestar de tu compañero peludo. Guardería, veterinario a domicilio, paseos y mucho más.</p>
    </section>

    <!-- Sección de servicios -->
    <section class="servicios" id="servicios">
        <h2>Nuestros Servicios</h2>
        <div class="servicios-grid">
            <div class="servicio-card">
                <h3><i class="fas fa-home"></i> Guardería Canina</h3>
                <p>Cuidado diurno y nocturno en instalaciones seguras</p>
                <ul>
                    <li>✓ Espacios separados por tamaño</li>
                    <li>✓ Ejercicio diario supervisado</li>
                    <li>✓ Alimentación personalizada</li>
                </ul>
            </div>
            
            <div class="servicio-card">
                <h3><i class="fas fa-stethoscope"></i> Veterinario a Domicilio</h3>
                <p>Atención veterinaria sin estrés para tu mascota</p>
                <ul>
                    <li>✓ Consultas y vacunación</li>
                    <li>✓ Urgencias 24 horas</li>
                    <li>✓ Seguimiento continuo</li>
                </ul>
            </div>
            
            <div class="servicio-card">
                <h3><i class="fas fa-walking"></i> Paseos Diarios</h3>
                <p>Paseadores certificados y con experiencia</p>
                <ul>
                    <li>✓ Seguimiento GPS</li>
                    <li>✓ Reporte de actividad</li>
                    <li>✓ Fotos del paseo</li>
                </ul>
            </div>
            
            <div class="servicio-card">
                <h3><i class="fas fa-cut"></i> Estética Canina</h3>
                <p>Servicios de belleza y cuidado especializado</p>
                <ul>
                    <li>✓ Baño y corte</li>
                    <li>✓ Cuidado de uñas</li>
                    <li>✓ Tratamientos especiales</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Sección chatbot -->
    <section class="chatbot-section" id="chatbot">
        <h2>Nuestro Asistente Virtual PetCare</h2>
        <div class="chatbot-container">
            <div class="chatbot-info">
                <h3>¿Necesitas ayuda rápida?</h3>
                <p>Nuestro chatbot está disponible 24/7 para resolver tus dudas sobre el cuidado de tu mascota.</p>
                
                <div class="chatbot-features">
                    <div class="feature">
                        <i class="fas fa-check-circle"></i>
                        <span>Responde preguntas frecuentes</span>
                    </div>
                    <div class="feature">
                        <i class="fas fa-check-circle"></i>
                        <span>Agenda citas automáticamente</span>
                    </div>
                    <div class="feature">
                        <i class="fas fa-check-circle"></i>
                        <span>Brinda primeros auxilios básicos</span>
                    </div>
                    <div class="feature">
                        <i class="fas fa-check-circle"></i>
                        <span>Recordatorios de vacunas</span>
                    </div>
                </div>
                
                <p><strong>Disponible en WhatsApp y en nuestra web</strong></p>
            </div>
            
            <div class="chatbot-demo">
                <div class="chat-header">
                    <h3>Asistente PetCare</h3>
                    <p>En línea • Disponible 24/7</p>
                </div>
                
                <div class="chat-messages">
                    <div class="message bot">
                        <p>¡Hola! Soy tu asistente de PetCare. ¿En qué puedo ayudarte hoy?</p>
                    </div>
                    <div class="message user">
                        <p>Mi perro no quiere comer hoy, ¿qué hago?</p>
                    </div>
                    <div class="message bot">
                        <p>Puede deberse a varias causas. Te recomiendo observar otros síntomas y si persiste, agendar una cita con nuestro veterinario.</p>
                    </div>
                </div>
                
                <div class="form-group">
                    <input type="text" placeholder="Escribe tu pregunta aquí..." id="chat-input">
                </div>
            </div>
        </div>
    </section>

    <!-- Formulario de contacto -->
    <section class="formulario-section" id="contacto">
        <h2>Solicita Información o Cita</h2>
        <form id="contactForm">
            <div class="form-row">
                <div class="form-group">
                    <label for="nombre">Nombre completo *</label>
                    <input type="text" id="nombre" required>
                </div>
                
                <div class="form-group">
                    <label for="email">Correo electrónico *</label>
                    <input type="email" id="email" required>
                </div>
            </div>
            
            <div class="form-row">
                <div class="form-group">
                    <label for="telefono">Teléfono</label>
                    <input type="tel" id="telefono">
                </div>
                
                <div class="form-group">
                    <label for="mascota">Tipo de mascota *</label>
                    <select id="mascota" required>
                        <option value="">Selecciona...</option>
                        <option value="perro">Perro</option>
                        <option value="gato">Gato</option>
                        <option value="otro">Otro</option>
                    </select>
                </div>
            </div>
            
            <div class="form-group">
                <label for="servicio">Servicio de interés</label>
                <select id="servicio">
                    <option value="">Todos los servicios</option>
                    <option value="guarderia">Guardería</option>
                    <option value="veterinario">Veterinario</option>
                    <option value="paseos">Paseos</option>
                    <option value="estetica">Estética</option>
                </select>
            </div>
            
            <div class="form-group">
                <label for="mensaje">Mensaje o consulta</label>
                <textarea id="mensaje" rows="4" placeholder="Describe brevemente lo que necesitas para tu mascota..."></textarea>
            </div>
            
            <button type="submit">Enviar Solicitud</button>
        </form>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>PetCare Solutions</h3>
                <p>Cuidamos de tu mascota como si fuera nuestra.</p>
            </div>
            
            <div class="footer-section">
                <h3>Contacto</h3>
                <p><i class="fas fa-phone"></i> +34 123 456 789</p>
                <p><i class="fas fa-envelope"></i> info@petcaresolutions.com</p>
                <p><i class="fas fa-map-marker-alt"></i> Calle Mascotas 123, Madrid</p>
            </div>
            
            <div class="footer-section">
                <h3>Horario</h3>
                <p>Lunes a Viernes: 9:00-20:00</p>
                <p>Sábados: 10:00-14:00</p>
                <p>Urgencias: 24/7</p>
            </div>
        </div>
        
        <p>&copy; 2023 PetCare Solutions. Todos los derechos reservados.</p>
    </footer>

    <script>
        // Validación del formulario
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const nombre = document.getElementById('nombre').value.trim();
            const email = document.getElementById('email').value.trim();
            const mascota = document.getElementById('mascota').value;
            
            // Validación básica
            if (!nombre || !email || !mascota) {
                alert('Por favor, completa todos los campos obligatorios (*)');
                return;
            }
            
            if (!validateEmail(email)) {
                alert('Por favor, introduce un email válido');
                return;
            }
            
            // Simulación de envío
            alert('¡Gracias ' + nombre + '! Tu solicitud ha sido enviada. Te contactaremos en menos de 24 horas.');
            this.reset();
        });
        
        function validateEmail(email) {
            const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            return re.test(email);
        }
        
        // Navegación suave
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Chatbot simple
        document.getElementById('chat-input').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                const userMessage = this.value.trim();
                if (userMessage) {
                    const chatMessages = document.querySelector('.chat-messages');
                    
                    // Añadir mensaje del usuario
                    const userMsgDiv = document.createElement('div');
                    userMsgDiv.className = 'message user';
                    userMsgDiv.innerHTML = '<p>' + userMessage + '</p>';
                    chatMessages.appendChild(userMsgDiv);
                    
                    // Limpiar input
                    this.value = '';
                    
                    // Respuesta automática después de 1 segundo
                    setTimeout(() => {
                        const responses = [
                            "Entiendo tu pregunta. ¿Podrías darme más detalles?",
                            "Te recomiendo agendar una cita con nuestro veterinario para una evaluación completa.",
                            "Para eso necesito saber la edad y raza de tu mascota.",
                            "Puedes llamarnos al 123 456 789 para una consulta inmediata.",
                            "Recuerda que ofrecemos servicio de urgencias 24/7."
                        ];
                        
                        const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                        
                        const botMsgDiv = document.createElement('div');
                        botMsgDiv.className = 'message bot';
                        botMsgDiv.innerHTML = '<p>' + randomResponse + '</p>';
                        chatMessages.appendChild(botMsgDiv);
                        
                        // Scroll al último mensaje
                        chatMessages.scrollTop = chatMessages.scrollHeight;
                    }, 1000);
                }
            }
        });
    </script>
</body>
</html>
