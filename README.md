# Panama Paradise Tours - Landing Page

Landing page elegante y moderna para agencia de turismo en Panamá especializada en viajes a las mejores playas del país.

## 🚀 Características

- **Diseño elegante y moderno** con imágenes impactantes
- **Totalmente responsive** - Se adapta a todos los dispositivos
- **Optimizado para conversión** - Diseñado para vender
- **Fácil de personalizar** - Código limpio y bien estructurado
- **Tecnología simple** - HTML, CSS y JavaScript vanilla (sin frameworks)
- **Rápido y ligero** - Carga rápida sin dependencias pesadas

## 📋 Secciones Incluidas

1. **Hero Section** - Imagen impactante con call-to-action
2. **Características** - 4 beneficios principales
3. **Destinos Populares** - 6 destinos principales con imágenes
4. **Servicios** - Listado de servicios ofrecidos
5. **Testimonios** - Reseñas de clientes
6. **CTA Section** - Llamada a la acción con descuento
7. **Formulario de Contacto** - Formulario completo de reservas
8. **Footer** - Información de contacto y enlaces

## 🛠️ Tecnologías Utilizadas

- HTML5
- CSS3 (Variables CSS, Flexbox, Grid)
- JavaScript Vanilla (ES6+)
- Google Fonts (Poppins)
- Unsplash API para imágenes

## 📁 Estructura del Proyecto

```
landingpage/
│
├── index.html          # Estructura principal
├── styles.css          # Estilos y diseño
├── script.js           # Interactividad y animaciones
└── README.md           # Este archivo
```

## 🚀 Cómo Usar

1. Abre el archivo `index.html` en tu navegador
2. O si tienes un servidor local, puedes usar:
   ```bash
   # Con Python
   python -m http.server 8000
   
   # Con Node.js (http-server)
   npx http-server
   ```

## ✨ Personalización

### Cambiar Imágenes

Las imágenes actuales vienen de Unsplash. Para usar tus propias imágenes:

1. Reemplaza las URLs en `index.html` en las secciones:
   - Hero section (línea ~29)
   - Destination cards (cada card tiene su imagen)

### Cambiar Colores

Los colores se pueden modificar en `styles.css` en la sección `:root`:

```css
:root {
    --primary-color: #0066cc;
    --secondary-color: #00b8d4;
    --accent-color: #ff6b35;
    /* ... */
}
```

### Modificar Contenido

- Textos: Edita directamente en `index.html`
- Secciones: Agrega o quita secciones siguiendo la estructura existente
- Formulario: El formulario actualmente muestra mensajes de éxito/error. Para conectar a un backend, modifica la función de submit en `script.js`

## 📱 Responsive Design

El diseño está optimizado para:
- 📱 Móviles (< 480px)
- 📱 Tablets (480px - 768px)
- 💻 Desktop (> 768px)

## 🎨 Mejoras Futuras Sugeridas

1. **Backend Integration**: Conectar formulario a un servidor/API
2. **CMS**: Integrar con un CMS para gestionar contenido fácilmente
3. **Pagos**: Agregar integración de pasarelas de pago
4. **Multi-idioma**: Añadir soporte para múltiples idiomas
5. **SEO**: Optimizar meta tags y estructura semántica
6. **Analytics**: Integrar Google Analytics o similar

## 📞 Soporte

Para cualquier pregunta o mejora, no dudes en contactar.

---

**Desarrollado con ❤️ para Panama Paradise Tours**
