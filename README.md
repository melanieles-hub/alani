# Mi Cafetería - Página Web

Página web moderna para cafetería con elementos multimedia.

## Estructura del Proyecto

```
Mi Cafeteria/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── media/              # Carpeta para recursos multimedia
│   ├── cafe-video.mp4  # Video de fondo para hero section
│   ├── cafe-music.mp3  # Audio ambiente
│   ├── espresso.jpg    # Imagen de espresso
│   ├── cappuccino.jpg  # Imagen de cappuccino
│   ├── latte.jpg       # Imagen de latte
│   ├── mocha.jpg       # Imagen de mocha
│   ├── cafeteria-interior.jpg
│   ├── barista.jpg
│   ├── granos-cafe.jpg
│   ├── cafe-arte.jpg
│   ├── pasteles.jpg
│   └── terraza.jpg
└── README.md
```

## Características

✅ **Diseño Responsive** - Se adapta a todos los dispositivos
✅ **Video de Fondo** - Video hero section con autoplay
✅ **Reproductor de Audio** - Música ambiente
✅ **Galería de Imágenes** - Showcase del local y productos
✅ **Menú Interactivo** - Tarjetas con hover effects
✅ **Navegación Fija** - Header que permanece visible

## Cómo Usar

1. **Agregar tus archivos multimedia** en la carpeta `media/`:
   - Video: `cafe-video.mp4` (recomendado: 1920x1080, formato MP4)
   - Audio: `cafe-music.mp3` (música ambiente)
   - Imágenes: archivos JPG según la lista arriba

2. **Abrir el archivo** `index.html` en tu navegador

3. **Personalizar**:
   - Edita los textos en `index.html`
   - Cambia colores en `styles.css`
   - Actualiza precios y productos del menú

## Recomendaciones para Multimedia

### Video
- Formato: MP4 (H.264)
- Resolución: 1920x1080 o 1280x720
- Duración: 10-30 segundos (loop)
- Tamaño: < 10MB

### Audio
- Formato: MP3
- Calidad: 128-192 kbps
- Música instrumental o jazz suave

### Imágenes
- Formato: JPG
- Resolución: 800x600 mínimo
- Optimizadas para web

## Fuentes Gratuitas de Multimedia

- **Pexels Videos**: https://www.pexels.com/videos/
- **Pixabay**: https://pixabay.com/
- **Unsplash**: https://unsplash.com/
- **Free Music Archive**: https://freemusicarchive.org/

## Navegador

Abre `index.html` directamente en tu navegador o usa un servidor local:
```bash
# Con Python
python -m http.server 8000

# Con Node.js (npx)
npx http-server
```

Luego visita: `http://localhost:8000`
