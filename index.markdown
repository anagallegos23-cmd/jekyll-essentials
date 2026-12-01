---
layout: home
list_title: Bitácora Técnica y Publicaciones
---

<div class="hero-banner">
  <h2>Desarrollo Web Estático con Jekyll & GitHub Pages</h2>
  <p>Proyecto práctico del curso <strong>GitHub Essentials</strong>. Explora cómo combinar arquitectura modular en Ruby con interfaces modernas e interactivas.</p>
  <button class="btn-interactivo" onclick="mostrarMensaje()">✨ Ver Estado del Despliegue</button>
  <p id="alerta-estado" class="alerta-oculta">✅ Sitio compilado con Jekyll 4.4.1 y activo en la rama <code>gh-pages</code>.</p>
</div>

<div class="tarjetas-grid">
  <div class="tarjeta-dinamica">
    <h3>🚀 Arquitectura Modular</h3>
    <p>Separación entre configuración (<code>_config.yml</code>), contenido en Markdown y estilos Sass personalizados.</p>
  </div>
  <div class="tarjeta-dinamica">
    <h3>🔄 Control de Versiones</h3>
    <p>Flujo completo desde terminal con Git Bash: validación en <code>localhost:4000</code> y despliegue continuo.</p>
  </div>
  <div class="tarjeta-dinamica">
    <h3>⚡ Comparativa No-Code</h3>
    <p>Integración de rutas múltiples equivalente a los generadores visuales como Stronglify.</p>
  </div>
</div>

<script>
function mostrarMensaje() {
  const alerta = document.getElementById('alerta-estado');
  alerta.style.display = (alerta.style.display === 'block') ? 'none' : 'block';
}
</script>
