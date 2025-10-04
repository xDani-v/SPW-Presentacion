<template>
  <div id="app" :class="{'dark-mode': darkMode}">
    <!-- Fondo animado -->
    <div class="animated-bg">
      <div v-for="n in 20" :key="n" class="floating-shape" :style="getShapeStyle(n)"></div>
    </div>

    <!-- Botón modo oscuro -->
    <button @click="toggleDarkMode" class="theme-toggle">
      <span class="theme-icon">{{ darkMode ? '☀️' : '🌙' }}</span>
    </button>

    <!-- Navegación -->
    <nav class="navbar" :class="{'scrolled': scrolled}">
      <div class="nav-content">
        <div class="nav-logo">
          <span class="logo-text">xDani-v</span>
        </div>
        <ul class="nav-links">
          <li v-for="(link, index) in navLinks" :key="index">
            <a :href="link.href" @click="scrollToSection(link.href, $event)">
              {{ link.text }}
            </a>
          </li>
        </ul>
        <button class="mobile-menu-btn" @click="toggleMobileMenu">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </nav>

    <!-- Mobile Menu -->
    <div class="mobile-menu" :class="{'active': mobileMenuOpen}">
      <div class="mobile-menu-content">
        <a
          v-for="(link, index) in navLinks"
          :key="index"
          :href="link.href"
          @click="scrollToSection(link.href, $event)"
          class="mobile-menu-link"
        >
          {{ link.text }}
        </a>
      </div>
    </div>

    <!-- Hero Section -->
    <section id="home" class="hero">
      <div class="hero-content">
        <div class="hero-image" @mouseenter="startImageFloat" @mouseleave="stopImageFloat">
          <img
            :src="profileImage"
            alt="Daniel"
            class="profile-img"
            :style="imageStyle"
          />
          <div class="image-glow"></div>
          <div class="status-indicator">
            <div class="status-dot"></div>
            <span class="status-text">Disponible para proyectos</span>
          </div>
        </div>
        <div class="hero-text">
          <div class="badge">🚀 Desarrollador Frontend</div>
          <h1 class="hero-title">
            <span class="title-line">Hola, soy</span>
            <span class="title-name">Daniel Villano</span>
          </h1>
          <div class="typing-container">
            <p class="hero-subtitle">
              <span class="typing-text">{{ currentText }}</span>
              <span class="typing-cursor">|</span>
            </p>
          </div>
          <p class="hero-description">
            Especializado en crear experiencias web excepcionales con Vue.js y tecnologías modernas.
            Combino diseño creativo con código eficiente para construir productos digitales que marcan la diferencia.
          </p>
          <div class="hero-stats">
            <div class="hero-stat">
              <div class="stat-number">25+</div>
              <div class="stat-label">Proyectos</div>
            </div>
            <div class="hero-stat">
              <div class="stat-number">3+</div>
              <div class="stat-label">Años Exp.</div>
            </div>
            <div class="hero-stat">
              <div class="stat-number">98%</div>
              <div class="stat-label">Satisfacción</div>
            </div>
          </div>
          <div class="hero-buttons">
            <button @click="scrollToSection('#projects')" class="btn btn-primary">
              <span class="btn-text">Explorar Proyectos</span>
              <span class="btn-arrow">→</span>
            </button>
            <a href="https://github.com/xDani-v" target="_blank" class="btn btn-secondary">
              <span class="btn-icon">💻</span>
              <span class="btn-text">GitHub</span>
            </a>
            <button @click="scrollToSection('#contact')" class="btn btn-outline">
              <span class="btn-text">Contactar</span>
              <span class="btn-icon">📧</span>
            </button>
          </div>
        </div>
      </div>
      <div class="scroll-indicator" @click="scrollToSection('#about')">
        <div class="scroll-arrow"></div>
      </div>
    </section>

    <!-- Clients Section -->
    <section class="clients">
      <div class="container">
        <h3 class="clients-title">Tecnologías que domino</h3>
        <div class="clients-grid">
          <div v-for="(tech, index) in technologies" :key="index" class="tech-item">
            <span class="tech-icon">{{ tech.icon }}</span>
            <span class="tech-name">{{ tech.name }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
      <div class="container">
        <h2 class="section-title">Sobre Mí</h2>
        <div class="about-content">
          <div class="about-text">
            <div class="about-main">
              <p class="intro">
                Soy un <strong>Desarrollador Frontend apasionado</strong> con más de 3 años de experiencia
                creando aplicaciones web modernas y responsivas. Mi enfoque combina la elegancia del diseño
                con la eficiencia del código.
              </p>

              <div class="experience">
                <h3>🎯 Mi Experiencia</h3>
                <p>
                  He trabajado en diversos proyectos desde startups hasta empresas establecidas,
                  siempre buscando superar expectativas y entregar productos de alta calidad.
                </p>
              </div>

              <div class="approach">
                <h3>💡 Mi Enfoque</h3>
                <p>
                  Creo en el desarrollo iterativo, la comunicación constante con el cliente
                  y la búsqueda continua de soluciones innovadoras para problemas complejos.
                </p>
              </div>
            </div>

            <div class="stats">
              <div class="stat" v-for="(stat, index) in stats" :key="index">
                <div class="stat-number">{{ stat.number }}</div>
                <div class="stat-label">{{ stat.label }}</div>
              </div>
            </div>
          </div>

          <div class="about-details">
            <div class="skills-section">
              <h3>🛠️ Habilidades Técnicas</h3>
              <div class="skills-grid">
                <div class="skill-category">
                  <h4>Frontend</h4>
                  <div class="skill-list">
                    <span v-for="skill in frontendSkills" :key="skill" class="skill-tag">
                      {{ skill }}
                    </span>
                  </div>
                </div>
                <div class="skill-category">
                  <h4>Backend</h4>
                  <div class="skill-list">
                    <span v-for="skill in backendSkills" :key="skill" class="skill-tag">
                      {{ skill }}
                    </span>
                  </div>
                </div>
                <div class="skill-category">
                  <h4>Herramientas</h4>
                  <div class="skill-list">
                    <span v-for="skill in toolSkills" :key="skill" class="skill-tag">
                      {{ skill }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <div class="skills-chart">
              <h3>📊 Nivel de Dominio</h3>
              <div class="about-skills">
                <div class="skill" v-for="(skill, index) in skills" :key="index">
                  <div class="skill-header">
                    <span class="skill-name">{{ skill.name }}</span>
                    <span class="skill-percent">{{ skill.percent }}%</span>
                  </div>
                  <div class="skill-bar">
                    <div
                      class="skill-progress"
                      :style="{width: skill.percent + '%'}"
                    ></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="services">
      <div class="container">
        <h2 class="section-title">Servicios</h2>
        <div class="services-grid">
          <div v-for="(service, index) in services" :key="index" class="service-card">
            <div class="service-icon">{{ service.icon }}</div>
            <h3 class="service-title">{{ service.title }}</h3>
            <p class="service-description">{{ service.description }}</p>
            <ul class="service-features">
              <li v-for="(feature, fIndex) in service.features" :key="fIndex">
                ✅ {{ feature }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
      <div class="container">
        <h2 class="section-title">Proyectos Destacados</h2>
        <div class="projects-grid">
          <div
            v-for="(project, index) in projects"
            :key="index"
            class="project-card"
            @mouseenter="projectHover(index)"
            @mouseleave="projectHover(null)"
          >
            <div class="project-image" :style="{ background: project.color }">
              <div class="project-badge">{{ project.category }}</div>
              <div class="project-overlay">
                <div class="project-links">
                  <a :href="project.github" target="_blank" class="project-link">
                    <span class="link-icon">📁</span>
                    <span class="link-text">Código</span>
                  </a>
                  <a :href="project.demo" target="_blank" class="project-link" v-if="project.demo">
                    <span class="link-icon">🌐</span>
                    <span class="link-text">Demo</span>
                  </a>
                </div>
              </div>
            </div>
            <div class="project-info">
              <h3 class="project-title">{{ project.title }}</h3>
              <p class="project-description">{{ project.description }}</p>
              <div class="project-meta">
                <div class="project-duration">
                  <span class="meta-icon">⏱️</span>
                  {{ project.duration }}
                </div>
                <div class="project-status">
                  <span class="status-badge" :class="project.status">
                    {{ project.status }}
                  </span>
                </div>
              </div>
              <div class="project-tech">
                <span
                  v-for="(tech, techIndex) in project.technologies"
                  :key="techIndex"
                  class="tech-tag"
                >
                  {{ tech }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials">
      <div class="container">
        <h2 class="section-title">Testimonios</h2>
        <div class="testimonials-grid">
          <div v-for="(testimonial, index) in testimonials" :key="index" class="testimonial-card">
            <div class="testimonial-content">
              <div class="quote-icon">❝</div>
              <p class="testimonial-text">{{ testimonial.text }}</p>
              <div class="testimonial-author">
                <div class="author-avatar">{{ testimonial.avatar }}</div>
                <div class="author-info">
                  <div class="author-name">{{ testimonial.name }}</div>
                  <div class="author-role">{{ testimonial.role }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
      <div class="container">
        <h2 class="section-title">¿Trabajamos Juntos?</h2>
        <div class="contact-content">
          <div class="contact-info">
            <h3>💬 Conectemos</h3>
            <p class="contact-description">
              ¿Tienes un proyecto en mente? Estoy siempre abierto a discutir nuevas oportunidades
              y colaboraciones. ¡Hablemos sobre cómo puedo ayudar a hacer realidad tu visión!
            </p>

            <div class="contact-methods">
              <div class="contact-method">
                <span class="method-icon">📧</span>
                <div class="method-info">
                  <div class="method-label">Email</div>
                  <div class="method-value">villanodaniel8@gmail.com</div>
                </div>
              </div>
              <div class="contact-method">
                <span class="method-icon">💼</span>
                <div class="method-info">
                  <div class="method-label">Disponibilidad</div>
                  <div class="method-value">Freelance & Full-time</div>
                </div>
              </div>
              <div class="contact-method">
                <span class="method-icon">🚀</span>
                <div class="method-info">
                  <div class="method-label">Tiempo respuesta</div>
                  <div class="method-value">Menos de 24 horas</div>
                </div>
              </div>
            </div>

            <div class="contact-links">
              <a href="https://github.com/xDani-v" target="_blank" class="contact-link">
                <span class="contact-icon">💻</span>
                <span>GitHub</span>
              </a>
              <a href="#" class="contact-link">
                <span class="contact-icon">💼</span>
                <span>LinkedIn</span>
              </a>
              <a href="#" class="contact-link">
                <span class="contact-icon">🐦</span>
                <span>Twitter</span>
              </a>
            </div>
          </div>

          <div class="contact-form">
            <form @submit.prevent="sendMessage">
              <div class="form-row">
                <div class="form-group">
                  <label for="name">Nombre completo</label>
                  <input type="text" id="name" v-model="form.name" placeholder="Tu nombre" required>
                </div>
                <div class="form-group">
                  <label for="email">Email</label>
                  <input type="email" id="email" v-model="form.email" placeholder="tu@email.com" required>
                </div>
              </div>

              <div class="form-group">
                <label for="subject">Asunto</label>
                <input type="text" id="subject" v-model="form.subject" placeholder="¿En qué puedo ayudarte?" required>
              </div>

              <div class="form-group">
                <label for="budget">Presupuesto aproximado</label>
                <select id="budget" v-model="form.budget">
                  <option value="">Seleccionar rango</option>
                  <option value="1k-5k">$1,000 - $5,000</option>
                  <option value="5k-10k">$5,000 - $10,000</option>
                  <option value="10k+">$10,000+</option>
                  <option value="por-definir">Por definir</option>
                </select>
              </div>

              <div class="form-group">
                <label for="message">Mensaje</label>
                <textarea id="message" v-model="form.message" placeholder="Cuéntame sobre tu proyecto..." rows="6" required></textarea>
              </div>

              <button type="submit" class="btn btn-primary btn-full">
                <span v-if="!sending" class="btn-text">Enviar Mensaje</span>
                <span v-else class="btn-text">Enviando...</span>
                <span class="btn-arrow" v-if="!sending">→</span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-section">
            <h3 class="footer-logo">xDani-v</h3>
            <p class="footer-description">
              Desarrollador Frontend especializado en crear experiencias web excepcionales
              con las tecnologías más modernas.
            </p>
            <div class="social-links">
              <a href="https://github.com/xDani-v" target="_blank" class="social-link">
                <span class="social-icon">💻</span>
              </a>
              <a href="#" class="social-link">
                <span class="social-icon">💼</span>
              </a>
              <a href="#" class="social-link">
                <span class="social-icon">🐦</span>
              </a>
            </div>
          </div>

          <div class="footer-section">
            <h4>Enlaces Rápidos</h4>
            <div class="footer-links">
              <a href="#home" @click="scrollToSection('#home', $event)">Inicio</a>
              <a href="#about" @click="scrollToSection('#about', $event)">Sobre Mí</a>
              <a href="#projects" @click="scrollToSection('#projects', $event)">Proyectos</a>
              <a href="#contact" @click="scrollToSection('#contact', $event)">Contacto</a>
            </div>
          </div>

          <div class="footer-section">
            <h4>Servicios</h4>
            <div class="footer-links">
              <a href="#">Desarrollo Web</a>
              <a href="#">Aplicaciones Vue.js</a>
              <a href="#">Consultoría Frontend</a>
              <a href="#">Mentoría</a>
            </div>
          </div>

          <div class="footer-section">
            <h4>Contacto</h4>
            <div class="footer-contact">
              <div class="contact-item">
                <span class="contact-icon">📧</span>
                daniel@example.com
              </div>
              <div class="contact-item">
                <span class="contact-icon">🌍</span>
                Disponible mundialmente
              </div>
            </div>
          </div>
        </div>

        <div class="footer-bottom">
          <p>&copy; 2024 Daniel Villanueva. Hecho con ❤️ y Vue.js</p>
          <div class="footer-credits">
            <span>🚀 Desarrollando el futuro, un pixel a la vez</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      darkMode: false,
      scrolled: false,
      mobileMenuOpen: false,
      profileImage: 'https://media.licdn.com/dms/image/v2/D4E03AQG5IoZvKLzZdg/profile-displayphoto-shrink_200_200/profile-displayphoto-shrink_200_200/0/1710437465576?e=1762387200&v=beta&t=2zQZXY8y_jrYWPYDJe3UkqkYVHYVD1qYEegRqT6SK5Q',
      imageFloat: false,
      imageStyle: {},
      currentText: '',
      textIndex: 0,
      charIndex: 0,
      isDeleting: false,
      typingSpeed: 100,
      navLinks: [
        { text: 'Inicio', href: '#home' },
        { text: 'Sobre Mí', href: '#about' },
        { text: 'Servicios', href: '#services' },
        { text: 'Proyectos', href: '#projects' },
        { text: 'Contacto', href: '#contact' }
      ],
      texts: [
        'Desarrollador Frontend',
        'Especialista en Vue.js',
        'Creador de Experiencias Digitales',
        'Amante del Código Limpio',
        'Apasionado por la Innovación'
      ],
      technologies: [
        { icon: '⚛️', name: 'React' },
        { icon: '🟢', name: 'Vue.js' },
        { icon: '🎨', name: 'CSS3' },
        { icon: '📱', name: 'Responsive' },
        { icon: '⚡', name: 'JavaScript' },
        { icon: '🔧', name: 'TypeScript' },
        { icon: '🎯', name: 'Node.js' },
        { icon: '📦', name: 'Webpack' }
      ],
      stats: [
        { number: '25+', label: 'Proyectos Completados' },
        { number: '3+', label: 'Años de Experiencia' },
        { number: '15+', label: 'Clientes Satisfechos' },
        { number: '50K+', label: 'Líneas de Código' }
      ],
      frontendSkills: ['Vue.js', 'React', 'JavaScript', 'TypeScript', 'HTML5', 'CSS3', 'SASS', 'Tailwind'],
      backendSkills: ['Node.js', 'Express', 'MongoDB', 'Firebase', 'REST APIs'],
      toolSkills: ['Git', 'Webpack', 'Vite', 'Figma', 'Adobe XD', 'Jest'],
      skills: [
        { name: 'Vue.js & React', percent: 95 },
        { name: 'JavaScript/TypeScript', percent: 90 },
        { name: 'CSS & Diseño Responsive', percent: 88 },
        { name: 'Node.js & Backend', percent: 75 },
        { name: 'UI/UX Design', percent: 70 },
        { name: 'Git & DevOps', percent: 85 }
      ],
      services: [
        {
          icon: '💻',
          title: 'Desarrollo Web',
          description: 'Creación de aplicaciones web modernas y responsivas con las últimas tecnologías.',
          features: ['Diseño responsive', 'Optimización SEO', 'Performance', 'Cross-browser']
        },
        {
          icon: '🚀',
          title: 'Aplicaciones Vue.js',
          description: 'Desarrollo de SPA y aplicaciones complejas con Vue.js y ecosistema.',
          features: ['Vuex/Pinia', 'Vue Router', 'Composition API', 'Testing']
        },
        {
          icon: '🎨',
          title: 'UI/UX Design',
          description: 'Diseño de interfaces intuitivas y experiencias de usuario excepcionales.',
          features: ['Prototipado', 'Design Systems', 'User Research', 'Wireframing']
        },
        {
          icon: '🔧',
          title: 'Consultoría Técnica',
          description: 'Asesoramiento en arquitectura frontend y mejores prácticas de desarrollo.',
          features: ['Code Review', 'Arquitectura', 'Mentoría', 'Optimización']
        }
      ],
      projects: [
        {
          title: 'E-commerce Moderno',
          description: 'Plataforma de e-commerce completa con carrito, pasarela de pago y panel administrativo.',
          technologies: ['Vue.js', 'Node.js', 'MongoDB', 'Stripe'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Fullstack',
          duration: '3 meses',
          status: 'Completado',
          color: 'linear-gradient(45deg, #667eea 0%, #764ba2 100%)'
        },
        {
          title: 'TaskFlow App',
          description: 'Aplicación de gestión de tareas con drag & drop, notificaciones y colaboración en equipo.',
          technologies: ['Vue.js', 'Firebase', 'Vuex', 'CSS3'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Frontend',
          duration: '2 meses',
          status: 'Completado',
          color: 'linear-gradient(45deg, #f093fb 0%, #f5576c 100%)'
        },
        {
          title: 'Portfolio AI',
          description: 'Portfolio interactivo con elementos de inteligencia artificial y animaciones avanzadas.',
          technologies: ['Vue.js', 'Three.js', 'AI API', 'WebGL'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Innovación',
          duration: '4 meses',
          status: 'En desarrollo',
          color: 'linear-gradient(45deg, #4facfe 0%, #00f2fe 100%)'
        },
        {
          title: 'HealthTracker',
          description: 'Aplicación de seguimiento de salud con gráficos, recordatorios y análisis de datos.',
          technologies: ['React', 'Chart.js', 'PWA', 'IndexedDB'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Mobile',
          duration: '5 meses',
          status: 'Completado',
          color: 'linear-gradient(45deg, #43e97b 0%, #38f9d7 100%)'
        },
        {
          title: 'Real Estate Platform',
          description: 'Plataforma inmobiliaria con mapas interactivos, filtros avanzados y realidad virtual.',
          technologies: ['Vue.js', 'Mapbox', '3D Tours', 'WebRTC'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Innovación',
          duration: '6 meses',
          status: 'En desarrollo',
          color: 'linear-gradient(45deg, #fa709a 0%, #fee140 100%)'
        },
        {
          title: 'Learning Management System',
          description: 'Sistema de gestión de aprendizaje con cursos, progreso y certificaciones.',
          technologies: ['Vue.js', 'Laravel', 'MySQL', 'WebSockets'],
          github: 'https://github.com/xDani-v',
          demo: '#',
          category: 'Education',
          duration: '4 meses',
          status: 'Completado',
          color: 'linear-gradient(45deg, #a8edea 0%, #fed6e3 100%)'
        }
      ],
      testimonials: [
        {
          text: 'Daniel transformó completamente nuestra plataforma web. Su atención al detalle y expertise en Vue.js fueron fundamentales para el éxito del proyecto.',
          name: 'María González',
          role: 'CEO en TechStartup',
          avatar: '👩‍💼'
        },
        {
          text: 'Trabajar con Daniel fue una experiencia excepcional. Entrega siempre más de lo esperado y su código es impecable.',
          name: 'Carlos Rodríguez',
          role: 'CTO en InnovateCorp',
          avatar: '👨‍💻'
        },
        {
          text: 'Increíble profesional. Su capacidad para entender necesidades complejas y traducirlas en soluciones efectivas es notable.',
          name: 'Ana Martínez',
          role: 'Product Manager',
          avatar: '👩‍🎨'
        }
      ],
      form: {
        name: '',
        email: '',
        subject: '',
        budget: '',
        message: ''
      },
      sending: false
    }
  },
  mounted() {
    this.handleScroll()
    this.startTyping()
    window.addEventListener('scroll', this.handleScroll)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll)
  },
  methods: {
    handleScroll() {
      this.scrolled = window.scrollY > 100
    },
    toggleDarkMode() {
      this.darkMode = !this.darkMode
    },
    toggleMobileMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen
    },
    getShapeStyle(index) {
      const sizes = [20, 30, 40, 50]
      const colors = this.darkMode
        ? ['#4a6cf7', '#6a89ff', '#8aa8ff', '#aac8ff']
        : ['#4a6cf7', '#6a89ff', '#8aa8ff', '#aac8ff']

      return {
        width: `${sizes[Math.floor(Math.random() * sizes.length)]}px`,
        height: `${sizes[Math.floor(Math.random() * sizes.length)]}px`,
        background: colors[Math.floor(Math.random() * colors.length)],
        left: `${Math.random() * 100}%`,
        animationDelay: `${Math.random() * 20}s`,
        animationDuration: `${15 + Math.random() * 20}s`
      }
    },
    startImageFloat() {
      this.imageFloat = true
      this.imageStyle = {
        transform: 'scale(1.05) rotate(5deg)',
        transition: 'transform 0.3s ease'
      }
    },
    stopImageFloat() {
      this.imageFloat = false
      this.imageStyle = {
        transform: 'scale(1) rotate(0deg)',
        transition: 'transform 0.3s ease'
      }
    },
    startTyping() {
      const type = () => {
        const current = this.textIndex % this.texts.length
        const fullText = this.texts[current]

        if (this.isDeleting) {
          this.currentText = fullText.substring(0, this.charIndex - 1)
          this.charIndex--
        } else {
          this.currentText = fullText.substring(0, this.charIndex + 1)
          this.charIndex++
        }

        let typeSpeed = this.typingSpeed

        if (this.isDeleting) {
          typeSpeed /= 2
        }

        if (!this.isDeleting && this.charIndex === fullText.length) {
          typeSpeed = 2000
          this.isDeleting = true
        } else if (this.isDeleting && this.charIndex === 0) {
          this.isDeleting = false
          this.textIndex++
          typeSpeed = 500
        }

        setTimeout(type, typeSpeed)
      }

      type()
    },
    scrollToSection(sectionId, event) {
      if (event) event.preventDefault()
      this.mobileMenuOpen = false
      const element = document.querySelector(sectionId)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' })
      }
    },
    projectHover(index) {
      const cards = document.querySelectorAll('.project-card')
      cards.forEach((card, i) => {
        if (index !== null && i !== index) {
          card.style.transform = 'scale(0.95)'
          card.style.opacity = '0.7'
        } else {
          card.style.transform = 'scale(1)'
          card.style.opacity = '1'
        }
      })
    },
    async sendMessage() {
      this.sending = true
      // Simulación de envío
      await new Promise(resolve => setTimeout(resolve, 2000))
      alert('¡Mensaje enviado! Te contactaré pronto.')
      this.form = { name: '', email: '', subject: '', budget: '', message: '' }
      this.sending = false
    }
  }
}
</script>

<style>
/* Estilos base (se mantienen igual que antes) */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-color: #4a6cf7;
  --secondary-color: #6a89ff;
  --accent-color: #8aa8ff;
  --text-dark: #2c3e50;
  --text-light: #7f8c8d;
  --bg-light: #ffffff;
  --bg-light-secondary: #f8f9fa;
  --bg-dark: #1a1a2e;
  --bg-dark-secondary: #16213e;
  --shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  --shadow-dark: 0 10px 30px rgba(0, 0, 0, 0.3);
  --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  --border-radius: 12px;
}

.dark-mode {
  --text-dark: #ffffff;
  --text-light: #bdc3c7;
  --bg-light: var(--bg-dark);
  --bg-light-secondary: var(--bg-dark-secondary);
  --shadow: var(--shadow-dark);
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  line-height: 1.6;
  color: var(--text-dark);
  background: var(--bg-light);
  transition: var(--transition);
  overflow-x: hidden;
}

#app {
  position: relative;
  min-height: 100vh;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* Fondo animado */
.animated-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  overflow: hidden;
}

.floating-shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.1;
  animation: float 25s infinite linear;
  filter: blur(1px);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px) rotate(0deg) translateX(0px);
  }
  25% {
    transform: translateY(-40px) rotate(90deg) translateX(20px);
  }
  50% {
    transform: translateY(20px) rotate(180deg) translateX(-20px);
  }
  75% {
    transform: translateY(-20px) rotate(270deg) translateX(10px);
  }
}

/* Botón tema */
.theme-toggle {
  position: fixed;
  top: 2rem;
  right: 2rem;
  z-index: 1000;
  background: var(--primary-color);
  color: white;
  border: none;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  transition: var(--transition);
  box-shadow: var(--shadow);
  display: flex;
  align-items: center;
  justify-content: center;
}

.theme-toggle:hover {
  transform: scale(1.1) rotate(15deg);
}

.theme-icon {
  font-size: 1.3rem;
}

/* Navegación */
.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  z-index: 1000;
  transition: var(--transition);
}

.dark-mode .navbar {
  background: rgba(26, 26, 46, 0.95);
}

.navbar.scrolled {
  box-shadow: var(--shadow);
}

.nav-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-logo .logo-text {
  font-weight: 700;
  font-size: 1.5rem;
  background: linear-gradient(45deg, var(--primary-color), var(--accent-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-links a {
  text-decoration: none;
  color: var(--text-dark);
  font-weight: 500;
  transition: var(--transition);
  position: relative;
  padding: 0.5rem 0;
}

.nav-links a:hover {
  color: var(--primary-color);
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--primary-color);
  transition: var(--transition);
}

.nav-links a:hover::after {
  width: 100%;
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  gap: 4px;
}

.mobile-menu-btn span {
  width: 25px;
  height: 3px;
  background: var(--text-dark);
  transition: var(--transition);
  border-radius: 2px;
}

.mobile-menu {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background: var(--bg-light);
  z-index: 999;
  transform: translateX(-100%);
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
}

.mobile-menu.active {
  transform: translateX(0);
}

.mobile-menu-content {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  text-align: center;
}

.mobile-menu-link {
  font-size: 1.5rem;
  text-decoration: none;
  color: var(--text-dark);
  font-weight: 600;
  transition: var(--transition);
  padding: 1rem 2rem;
  border-radius: var(--border-radius);
}

.mobile-menu-link:hover {
  background: var(--primary-color);
  color: white;
  transform: translateX(10px);
}

/* Hero Section Mejorada */
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 6rem 2rem 2rem;
}

.hero-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  max-width: 1200px;
  width: 100%;
}

.hero-image {
  position: relative;
  display: flex;
  justify-content: center;
  perspective: 1000px;
}

.profile-img {
  width: 320px;
  height: 320px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid var(--primary-color);
  position: relative;
  z-index: 2;
  box-shadow:
    var(--shadow),
    0 0 50px rgba(74, 108, 247, 0.3);
  transition: var(--transition);
}

.image-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 340px;
  height: 340px;
  border-radius: 50%;
  background: var(--primary-color);
  opacity: 0.1;
  filter: blur(20px);
  animation: pulse 3s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.1;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.1);
    opacity: 0.15;
  }
}

.status-indicator {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg-light);
  padding: 0.5rem 1rem;
  border-radius: 25px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  box-shadow: var(--shadow);
  z-index: 3;
}

.status-dot {
  width: 8px;
  height: 8px;
  background: #4CAF50;
  border-radius: 50%;
  animation: status-pulse 2s infinite;
}

@keyframes status-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.status-text {
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--text-dark);
}

.hero-text {
  text-align: left;
}

.badge {
  display: inline-block;
  background: rgba(74, 108, 247, 0.1);
  color: var(--primary-color);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 1rem;
  border: 1px solid rgba(74, 108, 247, 0.2);
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  line-height: 1.1;
}

.title-line {
  display: block;
  color: var(--text-light);
  font-weight: 400;
}

.title-name {
  display: block;
  background: linear-gradient(45deg, var(--primary-color), var(--accent-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.typing-container {
  margin-bottom: 1.5rem;
  min-height: 3rem;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: var(--text-light);
  font-weight: 500;
}

.typing-text {
  color: var(--primary-color);
  font-weight: 600;
}

.typing-cursor {
  animation: blink 1s infinite;
  color: var(--primary-color);
}

@keyframes blink {
  0%, 50% {
    opacity: 1;
  }
  51%, 100% {
    opacity: 0;
  }
}

.hero-description {
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--text-light);
  margin-bottom: 2rem;
}

.hero-stats {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
}

.hero-stat {
  text-align: center;
}

.hero-stat .stat-number {
  font-size: 1.8rem;
  font-weight: 800;
  color: var(--primary-color);
  margin-bottom: 0.25rem;
}

.hero-stat .stat-label {
  font-size: 0.9rem;
  color: var(--text-light);
  font-weight: 500;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 50px;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
  transition: var(--transition);
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1rem;
  position: relative;
  overflow: hidden;
}

.btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
  transition: left 0.5s;
}

.btn:hover::before {
  left: 100%;
}

.btn-primary {
  background: var(--primary-color);
  color: white;
  box-shadow: 0 5px 15px rgba(74, 108, 247, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(74, 108, 247, 0.4);
}

.btn-secondary {
  background: transparent;
  color: var(--text-dark);
  border: 2px solid var(--primary-color);
}

.btn-secondary:hover {
  background: var(--primary-color);
  color: white;
  transform: translateY(-3px);
}

.btn-outline {
  background: transparent;
  color: var(--text-dark);
  border: 2px solid var(--text-light);
}

.btn-outline:hover {
  border-color: var(--primary-color);
  color: var(--primary-color);
  transform: translateY(-3px);
}

.btn-full {
  width: 100%;
  justify-content: center;
}

.btn-arrow {
  transition: transform 0.3s ease;
}

.btn:hover .btn-arrow {
  transform: translateX(5px);
}

.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  cursor: pointer;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateX(-50%) translateY(0);
  }
  40% {
    transform: translateX(-50%) translateY(-10px);
  }
  60% {
    transform: translateX(-50%) translateY(-5px);
  }
}

.scroll-arrow {
  width: 30px;
  height: 30px;
  border-right: 3px solid var(--primary-color);
  border-bottom: 3px solid var(--primary-color);
  transform: rotate(45deg);
}

/* Clients Section */
.clients {
  padding: 3rem 0;
  background: var(--bg-light-secondary);
}

.clients-title {
  text-align: center;
  font-size: 1.2rem;
  color: var(--text-light);
  margin-bottom: 2rem;
  font-weight: 500;
}

.clients-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 1.5rem;
  align-items: center;
}

.tech-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background: var(--bg-light);
  border-radius: var(--border-radius);
  transition: var(--transition);
  box-shadow: var(--shadow);
}

.tech-item:hover {
  transform: translateY(-5px);
}

.tech-icon {
  font-size: 2rem;
}

.tech-name {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-dark);
}

/* Secciones */
section {
  padding: 5rem 0;
}

.section-title {
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 3rem;
  color: var(--text-dark);
  position: relative;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 4px;
  background: var(--primary-color);
  border-radius: 2px;
}

/* About Section Mejorada */
.about {
  background: var(--bg-light);
}

.about-content {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.about-text {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 3rem;
  align-items: start;
}

.about-main {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.intro {
  font-size: 1.2rem;
  line-height: 1.8;
  color: var(--text-dark);
}

.experience, .approach {
  background: var(--bg-light-secondary);
  padding: 1.5rem;
  border-radius: var(--border-radius);
  border-left: 4px solid var(--primary-color);
}

.experience h3, .approach h3 {
  color: var(--text-dark);
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

.experience p, .approach p {
  color: var(--text-light);
  line-height: 1.6;
}

.stats {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

.stat {
  text-align: center;
  padding: 1.5rem;
  background: var(--bg-light);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  transition: var(--transition);
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.stat:hover {
  transform: translateY(-5px);
  border-color: var(--primary-color);
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 800;
  color: var(--primary-color);
  margin-bottom: 0.5rem;
}

.stat-label {
  color: var(--text-light);
  font-size: 0.9rem;
  font-weight: 500;
}

.about-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.skills-section {
  background: var(--bg-light);
  padding: 2rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
}

.skills-section h3 {
  color: var(--text-dark);
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.skills-grid {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.skill-category h4 {
  color: var(--text-dark);
  margin-bottom: 1rem;
  font-size: 1.1rem;
  font-weight: 600;
}

.skill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.skill-tag {
  background: rgba(74, 108, 247, 0.1);
  color: var(--primary-color);
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
  transition: var(--transition);
  border: 1px solid rgba(74, 108, 247, 0.2);
}

.skill-tag:hover {
  background: var(--primary-color);
  color: white;
  transform: scale(1.05);
}

.skills-chart {
  background: var(--bg-light);
  padding: 2rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
}

.skills-chart h3 {
  color: var(--text-dark);
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.about-skills {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.skill {
  background: var(--bg-light);
  padding: 1.5rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  transition: var(--transition);
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.skill:hover {
  transform: translateX(10px);
  border-color: var(--primary-color);
}

.skill-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.skill-name {
  font-weight: 600;
  color: var(--text-dark);
  font-size: 1rem;
}

.skill-percent {
  color: var(--primary-color);
  font-weight: 700;
  font-size: 0.9rem;
}

.skill-bar {
  height: 8px;
  background: rgba(74, 108, 247, 0.1);
  border-radius: 4px;
  overflow: hidden;
  position: relative;
}

.skill-progress {
  height: 100%;
  background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
  border-radius: 4px;
  position: relative;
  transition: width 1.5s ease-in-out;
}

.skill-progress::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(100%);
  }
}

/* Services Section */
.services {
  background: var(--bg-light-secondary);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.service-card {
  background: var(--bg-light);
  padding: 2.5rem 2rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  transition: var(--transition);
  text-align: center;
  border: 1px solid rgba(74, 108, 247, 0.1);
  position: relative;
  overflow: hidden;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(45deg, var(--primary-color), var(--accent-color));
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.service-card:hover::before {
  transform: scaleX(1);
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.service-icon {
  font-size: 3rem;
  margin-bottom: 1.5rem;
}

.service-title {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 1rem;
}

.service-description {
  color: var(--text-light);
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.service-features {
  list-style: none;
  text-align: left;
}

.service-features li {
  padding: 0.5rem 0;
  color: var(--text-dark);
  font-size: 0.9rem;
  border-bottom: 1px solid rgba(74, 108, 247, 0.1);
}

.service-features li:last-child {
  border-bottom: none;
}

/* Projects Section Mejorada */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.project-card {
  background: var(--bg-light);
  border-radius: var(--border-radius);
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: var(--transition);
  cursor: pointer;
  position: relative;
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.project-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(45deg, var(--primary-color), var(--accent-color));
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.project-card:hover::before {
  transform: scaleX(1);
}

.project-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.project-image {
  height: 200px;
  position: relative;
  overflow: hidden;
}

.project-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: var(--primary-color);
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.7rem;
  font-weight: 600;
  z-index: 2;
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: var(--transition);
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.project-links {
  display: flex;
  gap: 1rem;
}

.project-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1.2rem;
  background: var(--primary-color);
  border-radius: 25px;
  color: white;
  text-decoration: none;
  transition: var(--transition);
  font-size: 0.9rem;
  font-weight: 500;
}

.project-link:hover {
  transform: scale(1.1);
  background: var(--accent-color);
}

.project-info {
  padding: 1.5rem;
}

.project-title {
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--text-dark);
}

.project-description {
  color: var(--text-light);
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.project-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(74, 108, 247, 0.1);
}

.project-duration {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: var(--text-light);
}

.status-badge {
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.7rem;
  font-weight: 600;
}

.status-badge.Completado {
  background: rgba(76, 175, 80, 0.1);
  color: #4CAF50;
  border: 1px solid rgba(76, 175, 80, 0.3);
}


.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tech-tag {
  background: rgba(74, 108, 247, 0.1);
  color: var(--primary-color);
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  transition: var(--transition);
  border: 1px solid rgba(74, 108, 247, 0.2);
}

.tech-tag:hover {
  background: var(--primary-color);
  color: white;
  transform: scale(1.05);
}

/* Testimonials Section */
.testimonials {
  background: var(--bg-light-secondary);
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.testimonial-card {
  background: var(--bg-light);
  padding: 2rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  transition: var(--transition);
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.testimonial-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.testimonial-content {
  position: relative;
}

.quote-icon {
  font-size: 3rem;
  color: var(--primary-color);
  opacity: 0.3;
  position: absolute;
  top: -1rem;
  left: -0.5rem;
}

.testimonial-text {
  color: var(--text-dark);
  line-height: 1.7;
  margin-bottom: 1.5rem;
  font-style: italic;
  position: relative;
  z-index: 1;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.author-avatar {
  width: 50px;
  height: 50px;
  background: var(--primary-color);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  color: white;
}

.author-info {
  display: flex;
  flex-direction: column;
}

.author-name {
  font-weight: 600;
  color: var(--text-dark);
  font-size: 1rem;
}

.author-role {
  color: var(--text-light);
  font-size: 0.8rem;
}

/* Contact Section Mejorada */
.contact {
  background: var(--bg-light);
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
}

.contact-info h3 {
  font-size: 1.8rem;
  margin-bottom: 1rem;
  color: var(--text-dark);
}

.contact-description {
  color: var(--text-light);
  margin-bottom: 2rem;
  font-size: 1.1rem;
  line-height: 1.7;
}

.contact-methods {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.contact-method {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: var(--bg-light-secondary);
  border-radius: var(--border-radius);
  transition: var(--transition);
}

.contact-method:hover {
  transform: translateX(10px);
  background: rgba(74, 108, 247, 0.05);
}

.method-icon {
  font-size: 1.5rem;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--primary-color);
  color: white;
  border-radius: 50%;
}

.method-label {
  font-size: 0.9rem;
  color: var(--text-light);
  margin-bottom: 0.25rem;
}

.method-value {
  font-weight: 600;
  color: var(--text-dark);
}

.contact-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1.2rem;
  background: var(--bg-light-secondary);
  border-radius: var(--border-radius);
  text-decoration: none;
  color: var(--text-dark);
  transition: var(--transition);
  font-weight: 500;
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.contact-link:hover {
  background: var(--primary-color);
  color: white;
  transform: translateY(-3px);
}

.contact-form {
  background: var(--bg-light);
  padding: 2rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  border: 1px solid rgba(74, 108, 247, 0.1);
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: var(--text-dark);
  font-weight: 500;
  font-size: 0.9rem;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  padding: 1rem 1.5rem;
  border: 2px solid rgba(74, 108, 247, 0.1);
  border-radius: var(--border-radius);
  background: var(--bg-light);
  color: var(--text-dark);
  font-family: inherit;
  transition: var(--transition);
  font-size: 1rem;
  resize: vertical;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(74, 108, 247, 0.1);
}

/* Footer Mejorado */
.footer {
  background: var(--bg-dark);
  color: white;
  padding: 4rem 0 2rem;
}

.footer-content {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-section h3,
.footer-section h4 {
  margin-bottom: 1.5rem;
  color: white;
}

.footer-logo {
  font-size: 1.8rem;
  font-weight: 700;
  background: linear-gradient(45deg, #4a6cf7, #8aa8ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.footer-description {
  color: rgba(255, 255, 255, 0.7);
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.footer-links {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.footer-links a {
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  transition: var(--transition);
}

.footer-links a:hover {
  color: var(--primary-color);
  transform: translateX(5px);
}

.footer-contact {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.9rem;
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding-top: 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-bottom p {
  color: rgba(255, 255, 255, 0.7);
  margin: 0;
}

.footer-credits {
  color: rgba(255, 255, 255, 0.5);
  font-size: 0.9rem;
}

/* Responsive */
@media (max-width: 968px) {
  .hero-content,
  .about-text,
  .about-details,
  .contact-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .hero-text {
    text-align: center;
  }

  .hero-title {
    font-size: 2.8rem;
  }

  .footer-content {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 768px) {
  .nav-links {
    display: none;
  }

  .mobile-menu-btn {
    display: flex;
  }

  .hero {
    padding: 8rem 1rem 2rem;
  }

  .hero-title {
    font-size: 2.3rem;
  }

  .profile-img {
    width: 250px;
    height: 250px;
  }

  .image-glow {
    width: 270px;
    height: 270px;
  }

  .section-title {
    font-size: 2rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .footer-content {
    grid-template-columns: 1fr;
  }

  .theme-toggle {
    top: 1rem;
    right: 1rem;
    width: 45px;
    height: 45px;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 1rem;
  }

  .hero-title {
    font-size: 2rem;
  }

  .hero-buttons {
    flex-direction: column;
    align-items: center;
  }

  .btn {
    width: 100%;
    justify-content: center;
  }

  .profile-img {
    width: 200px;
    height: 200px;
  }

  .image-glow {
    width: 220px;
    height: 220px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .services-grid {
    grid-template-columns: 1fr;
  }
}
</style>
