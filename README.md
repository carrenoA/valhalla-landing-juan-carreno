# Valhalla · Landing page

Landing page de Valhalla. Sitio de una sola página construido con HTML5 y CSS, sin JavaScript.

**Nombre completo:** Juan David Carreño Arias
**Clan:** Nakamoto
**Cohorte:** #8

## Enlaces

- **Repositorio:** https://github.com/carrenoA/valhalla-landing-juan-carreno
- **Sitio publicado (GitHub Pages):** https://carrenoa.github.io/valhalla-landing-juan-carreno/

## Capturas

### Móvil (375 px)

![Vista móvil de 375 px](assets/img/readme/mobile-375.png)

### Escritorio (1440 px)

![Vista de escritorio de 1440 px](assets/img/readme/desktop-1440.png)

### Validador W3C

![Resultado del validador W3C](assets/img/readme/w3c-validator.png)

## Estructura del proyecto

```
valhalla-landing-[nombre]-[apellido]/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md
```

## Decisiones técnicas

### 1. Por qué `<figure>`, `<blockquote>` y `<figcaption>` en testimonios

Cada testimonio es una cita de una persona real, y HTML tiene elementos para eso. `<blockquote>` marca el texto citado, y `<figcaption>` asocia el nombre y el cargo a esa cita. Con `<div>` y `<p>` el lector de pantalla no sabría que el texto proviene de otra persona. `<cite>` no se usó para el nombre porque, según la especificación, está reservado para títulos de obras. La cita y su autor quedan dentro de `<figure>` porque forman una sola unidad de contenido.

### 2. Grid para el layout general y Flexbox para los componentes

- **Grid** en `.main`, que coloca FAQ y boletín en dos columnas desde 913 px, y en `.pricing__grid`, que reparte los tres planes. Grid resuelve bien la alineación en dos dimensiones, y `minmax(0, 1fr)` evita que el contenido ancho empuje la columna fuera de la pantalla.
- **Flexbox** en el header, en los botones, en el formulario de suscripción y en el footer. Son componentes de una sola dimensión, y en el footer `justify-content: space-between` pone el copyright a la izquierda y los enlaces a la derecha.

### 3. Menú móvil sin JavaScript

El menú usa un `<input type="checkbox">` oculto con un `<label>` que funciona como botón. Al marcar el checkbox, el selector `.site-header__menu-input:checked ~ .site-header__nav` muestra la navegación. Tres decisiones lo hacen accesible:

- El input se oculta con `clip-path: inset(50%)` y no con `display: none`. Así sigue recibiendo foco con Tab y conserva el estado para lectores de pantalla.
- El `~` depende del orden del marcado: el input va antes de la navegación.
- El `<label>` tiene el texto "Menú", que es su nombre accesible, y el icono de tres líneas tiene `aria-hidden="true"`.

El mismo principio se usa para la pausa del carrusel de testimonios.

## Plus realizados

- **Plus A · Tailwind CSS v3.4.17 por CDN.** Solo se aplicó a la sección `#pricing`. Elegí Tailwind sobre Bootstrap porque sus utilidades permiten usar los tokens del sistema de diseño directamente en el HTML y personalizar los breakpoints sin pelear con estilos preconfigurados. Para que no interfiriera con el CSS vanilla, se desactivó `preflight` y se sobrescribieron los `screens` para que `sm:`, `md:` y `lg:` usen 913 px, respetando el breakpoint único del brief.
- **Plus B · IA.** Documentado en [PROMPTS.md](PROMPTS.md).

## Declaración de uso de IA

Sí. Usé un asistente de IA como apoyo puntual para revisar la semántica del HTML, redactar algunas reglas de CSS y revisar la configuración de Tailwind. Todas las decisiones, el código entregado y los commits los revisé, probé y puedo explicarlos. Los prompts utilizados, la respuesta que obtuve y lo que conservé o cambié están documentados en [PROMPTS.md](PROMPTS.md).

## Retos encontrados

- **Desbordamiento horizontal en móvil.** Las columnas de la grid se expandían por el ancho mínimo del input del formulario. Lo resolví con `minmax(0, 1fr)`, `min-width: 0` y `width: 100%` en el input, en lugar de ocultar el desborde con `overflow-x: hidden`.
- **Carrusel sin JavaScript.** Sin scripts no había forma de cambiar de testimonio al hacer clic, así que la rotación se resolvió con `animation` y `animation-delay` en CSS. Como el movimiento automático debe poder detenerse (WCAG 2.2.2), agregué un botón de pausa con checkbox oculto, y `prefers-reduced-motion` muestra solo el primer testimonio.
- **Colores de Tailwind que no aplicaban.** Las utilidades personalizadas como `bg-accent` no funcionaban en tamaños grandes porque el bloque `tailwind.config` se ejecutaba antes de que cargara el CDN. Lo corregí poniendo el CDN primero y la configuración después.
- **Menú que no se cierra al elegir una sección en móvil.** Sin JavaScript, el checkbox sigue marcado después de tocar un enlace. Es una limitación conocida que documento aquí; el usuario puede cerrarlo con el mismo botón "Menú".
