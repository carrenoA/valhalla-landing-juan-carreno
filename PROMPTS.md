# Primer prompt:
"Hola, quiero que revises este código HTML con base en la skill que te estoy mandando
Quiero que indiques errores y mejoras de html semantico que puedo tener antes de empezar con mi CSS"

La skill fue hecha por mí y está en el archivo SKILL.md, la trabajé por medio de la interfaz de Claude.

*Objetivo:* Mi objetivo con este prompt era que la IA me ayudara a revisar algunas fallas o mejoras a nivel de SEO y HTML semántico para así poder empezar con CSS con una buena estructura HTML y no estar modificando el HTML luego.

*Resultado de la IA:* Me indicó que debo manejar de mejor manera el tema de la navegación porque anteriormente en mi link de Inicio en mi navbar mandaba al usuario al tope de la página porque tenía href="#" en vez de href="#home", me pareció una buena sugerencia y decidí implementarla. También en el tema de testimonios, anteriormente había utilizado 'cite' pero este hace más referencia a un enlace, libro o fuente más que a una persona, por lo que lo modifiqué a 'figcaption'.

Lo que no me gustó y decidí no implementar fue en el form donde tengo el input de correo, me sugirió colocarlo como 'required' y en el 'form' asignarle un 'action' real, pero debido al scope actual de la prueba he decidido no aplicar estas sugerencias y mantener el código como lo tenía en esas partes. 