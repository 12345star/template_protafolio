# Template Portafolio

Este es un portafolio web personal creado con HTML, CSS y JavaScript.  
Está diseñado para ser responsivo, accesible y optimizado para rendimiento.  
Incluye soporte para PWA (Progressive Web App) con notificaciones.

## Características

- **Diseño Responsivo:** Se adapta a diferentes tamaños de pantalla (móvil, tablet, escritorio).
- **PWA:** Se puede instalar como aplicación en dispositivos compatibles.
- **Notificaciones:** Permite enviar notificaciones push (requiere permiso del usuario).
- **Optimización:** Código limpio, imágenes optimizadas y carga rápida.
- **Accesibilidad:** Estructura semántica y atributos ARIA para mejorar la accesibilidad.
- **Secciones:**
    - Inicio: Presentación personal y resumen de habilidades.
    - Proyectos: Listado de proyectos con enlaces a repositorios.
    - Contacto: Formulario de contacto y enlaces a redes sociales.
    - CV: Descarga del currículum vitae en formato PDF.

## Estructura de carpetas

```
html-portafolio/
├── README.md
├── LICENSE
├── index.html
├── style.css
├── script.js
├── images/
│   ├── profile.jpg
│   └── ...
├── pwa/
│   ├── manifest.json
│   └── service-worker.js
```

- `index.html`: Contenido principal del portafolio.
- `style.css`: Estilos CSS para el diseño.
- `script.js`: Funcionalidades JavaScript (menú móvil, scroll, notificaciones).
- `images/`: Imágenes del portafolio (foto de perfil, logos, etc.).
- `pwa/`: Archivos PWA (manifest y service worker).
- `manifest.json`: Metadatos de la PWA (nombre, íconos, etc.).
- `service-worker.js`: Script para habilitar PWA (cache, notificaciones).
- `LICENSE`: Archivo con la licencia MIT.
- `README.md`: Este archivo.

## Instalación

1. Clona este repositorio:

   ```bash
   git clone https://github.com/tu-usuario/html-portafolio.git
   ```

2. Abre el archivo `index.html` en tu navegador.

## Personalización

1. Edita el archivo `index.html` para agregar tu información personal, proyectos y enlaces.
2. Reemplaza las imágenes en la carpeta `images/` con tus propias imágenes.
3. Modifica el archivo `style.css` para cambiar los estilos y colores.
4. Edita el archivo `manifest.json` para personalizar el nombre, descripción e íconos de la PWA.
5. Actualiza el archivo `script.js` para agregar o modificar funcionalidades JavaScript.

## PWA (Progressive Web App)

Este portafolio es una PWA, lo que significa que se puede instalar como una aplicación en dispositivos compatibles.

1. Abre el portafolio en un navegador compatible (Chrome, Edge, Safari).
2. Busca el icono de "Instalar" en la barra de direcciones o en el menú del navegador.
3. Haz clic en "Instalar" para agregar el portafolio a tu pantalla de inicio.

## Licencia

Este proyecto está licenciado bajo la Licencia MIT.  
Consulta el archivo `LICENSE` para obtener más información.

## Autor

Tu Nombre

## Contacto

[GitHub de David](https://github.com/12345star)
