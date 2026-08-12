# ejemplodana

Sitio web de ejemplo: una pequeña landing de un taller de cerámica ficticio en Elche.
HTML, CSS y JavaScript puros, sin dependencias ni proceso de compilación.

## Estructura

```
.
├── index.html        Página principal (hero, piezas, cursos, taller)
├── contacto.html     Formulario de reserva
├── css/
│   └── estilos.css   Todos los estilos, con variables de color en :root
├── js/
│   └── main.js       Menú de móvil y validación del formulario
└── README.md
```

## Cómo verlo en local

Abre `index.html` en el navegador, o levanta un servidor:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Publicarlo con GitHub Pages

1. Settings → Pages
2. Source: *Deploy from a branch*
3. Branch: `main`, carpeta `/ (root)` → Save

En un par de minutos estará en `https://vivirdeia.github.io/ejemplodana/`.

## Personalizar

Los colores están en `css/estilos.css`, arriba del todo:

```css
:root {
  --porcelana: #f2f4f3;
  --cobalto:   #16386b;
  --ocre:      #c98a2b;
}
```

Cambiando esas tres variables cambia todo el sitio.

El formulario de contacto no envía nada: valida en el navegador y muestra un mensaje.
Para que envíe de verdad, conecta el `submit` de `js/main.js` a un servicio tipo
Formspree, Netlify Forms o tu propio endpoint.

---

Contenido, precios y datos de contacto son ficticios.
