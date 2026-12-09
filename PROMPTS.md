# Primer prompt:
**"Hola, quiero que revises este código HTML con base en la skill que te estoy mandando
Quiero que indiques errores y mejoras de html semantico que puedo tener antes de empezar con mi CSS"**

La skill fue hecha por mí y está en el archivo SKILL.md, la trabajé por medio de la interfaz de Claude.

*Objetivo:* Mi objetivo con este prompt era que la IA me ayudara a revisar algunas fallas o mejoras a nivel de SEO y HTML semántico para así poder empezar con CSS con una buena estructura HTML y no estar modificando el HTML luego.

*Resultado de la IA:* Me indicó que debo manejar de mejor manera el tema de la navegación porque anteriormente en mi link de Inicio en mi navbar mandaba al usuario al tope de la página porque tenía href="#" en vez de href="#home", me pareció una buena sugerencia y decidí implementarla. También en el tema de testimonios, anteriormente había utilizado 'cite' pero este hace más referencia a un enlace, libro o fuente más que a una persona, por lo que lo modifiqué a 'figcaption'.

Lo que no me gustó y decidí no implementar fue en el form donde tengo el input de correo, me sugirió colocarlo como 'required' y en el 'form' asignarle un 'action' real, pero debido al scope actual de la prueba he decidido no aplicar estas sugerencias y mantener el código como lo tenía en esas partes.

---

# Segundo prompt:
**"Genera el CSS que solicita la tercera actividad de la página 7, utiliza CSS con metodología BEM para mayor trazabilidad, toma como base los diseños de referencia de la página 9 y 10 del PDF y la paleta de colores de la página 3, si tienes preguntas o sugerencias hazlas antes de entregarme el código"**

*Objetivo:* Agilizar la aplicación de estilos CSS.

*Resultado de la IA:* Me pasó una lista de 9 propuestas de implementación
Contradicciones del enunciado

1. ¿JavaScript sí o no? La página 2 dice "Cero JavaScript", pero la página 4 pide crear js/main.js con addEventListener. Propongo resolverlo con CSS puro: el menú móvil con <details> o con un checkbox oculto + <label>, y el carrusel con scroll-snap y :target. ¿Lo confirmas?

2. Color de acento. La tabla de tokens define --color-accent: #D6F98A (lima), pero la nota dice que el naranja #FF7A1A sustituye cualquier verde o lima. Propongo --color-accent: #FF7A1A y --color-on-accent: #0D121C. El texto blanco sobre naranja tiene contraste bajo (~2.8:1), así que lo evitaría en botones y usaría el texto oscuro. ¿Te parece bien?

3. Breakpoint de Foundation. La excepción aprobada usa medium-6, pero Foundation define medium en 640px, no en 913px. Propongo no usar Foundation y hacer el layout con CSS Grid y Flexbox propios, para que todo el responsive dependa solo de 913px. Si prefieres usar Foundation, tendría que sobrescribir sus breakpoints.

Decisiones de diseño

4. Errores de correo. El token --color-error debe mostrarse cuando el correo es inválido, y sin JS no hay validación en vivo. Propongo usar :user-invalid en CSS y reservar aria-describedby para el mensaje. ¿Está bien?

5. Tarjeta destacada de testimonios. En la referencia, la primera tarjeta es lima. ¿La destaco con --color-accent (naranja) o mantengo todas con --color-surface?

6. Carrusel. ¿Muestro las tres tarjetas en fila con scroll horizontal, o una sola visible a la vez con :target? Propongo scroll horizontal con scroll-snap y los tres indicadores circulares como enlaces, que es lo más fiel a la referencia.

7. Imagen de "Nosotros". ¿Uso una foto libre de Unsplash o Pexels, como permite el enunciado, o la ilustración de la referencia? Eso afecta el radio de 24px y el tamaño en móvil.

Sobre el HTML

8. ¿Aplico antes las correcciones de mi revisión anterior? Las clases BEM dependen de la estructura final del HTML. Propongo aplicar las correcciones primero (lang="es", <figure> en testimonios, un solo formulario de boletín, 'h2' en FAQ) y luego escribir el CSS. ¿Lo hacemos así?

9. Wrapper kx-shell-07. Propongo no darle estilos y usarlo solo como contenedor del layout general, para que no interfiera con BEM.


Por ejemplo en el punto 4 de esa lista le especifiqué **"el label del input del correo quiero que lo hagas invisible, solo lo mantenemos ahí por semantica, y si, aplica tu propuesta"**, era como lo quería trabajar para mantener la semántica pero seguir fiel al diseño de referencia

---
# Tercer prompt

**"en la seccion #services quiero que los servicios estén listados verticalmente a la derecha como está en la imagen de referencia, que en el precios el article de "pro" esté con otro contraste de colores ya que es el mejor plan. quiero que preguntas frecuentes esté a la izquierda y "¿Como podemos ayudarte?" a la derecha como indica en la imagen de referencia, son dos secciones aparte pero colocalos al mismo nivel. en lo que dicen nuestros clientes el diseño no es fiel a la imagen de referencia, no se manejan con flechas sino con puntos, el nombre de la persona está por debajo del comentario en el codigo que me entregaste, no hay iconos, quiero que utilicemos iconos para representar las fotos de las personas, utiliza iconos de personas, y en el footer colocaste el copyright arriba y los links quiero que hagas un space-between, para que quede en los extremos ambos elementos, copyright a la izquierda y links a la derecha"**

*Objetivo:* Tener un estilo fiel al diseño de referencia 

*Resultado de la IA:* Me generó una nueva estructura de 'figures', que fuera más acorde al diseño de referencia, con el nombre donde debía estar y el rol de la persona

Decidí dejar estar implementación y no cambiar nada porque el resultado visual me parecía que se acomodaba a lo solicitado en la guía de la página, los elementos estaban igual que en la guía, nombre, rol, comentario y foto, aunque yo decidí manejarlo por iconos y no por imágenes de personas.

---

# Cuarto prompt

**"generame el readme como dice en el entregable**

**Entregables.**

- **Enlace del repositorio público en GitHub.**
- **Enlace del sitio publicado en GitHub Pages.**
- **Archivo README.md que contenga:**
  - **Título del proyecto, nombre completo, clan y cohorte.**
  - **Enlaces al repositorio y al sitio publicado.**
  - **Capturas en móvil (375 px) y escritorio (1440 px), y captura del validador W3C.**
  - **Decisiones técnicas: 3 decisiones explicadas con tus palabras (por qué esa etiqueta, por qué Grid o Flexbox en esa sección, cómo resolviste el menú sin JavaScript…).**
  - **Plus realizados y, si hiciste el Plus A, qué framework elegiste y por qué.**
  - **Declaración de uso de IA (sí/no, en qué y dónde está documentado).**
  - **Retos encontrados y cómo los resolviste."**

*Objetivo:* No escribir la estructura del README a mano sino rellenar la información con lo que yo tengo y he trabajado

*Resultado de la IA:* Me generó la estructura completa del README.md en la raiz de mi proyecto, una plantilla vacía que para que yo fuera cambiando el nombre de la persona, clan, cohorte, para subir las imagenes que yo iba a tomar de las pruebas, subir los enlaces propios de mi repo y de la página desplegada en github pages

Decidí dejar la mayoria de la información, solamente eliminé la parte final que me agregó algo sobre cumplimiento de la norma ISO que en ningún momento solicité y tampoco lo pedían en los entregables ni dentro del README.

---

*¿En qué momento la IA te dio algo incorrecto y cómo lo detectaste? *
Cuando le pedí que me generara la README noté que incluyó algo que no había solicitado, me di cuenta cuando le di a preview al README.md, de resto no me generó nada mal solo que no me gustaba las sugerencias que proponia y yo le decía como quería abordar la situación y aplicabamos mi manera. 
