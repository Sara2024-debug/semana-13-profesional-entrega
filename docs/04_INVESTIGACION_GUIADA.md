# Investigación guiada

## Preguntas técnicas

1. ¿Qué diferencia hay entre validación del lado del cliente y validación del lado del servidor?

La validación del lado del cliente ocurre en el navegador, con HTML o JavaScript. Sirve para ayudar al usuario rápidamente. La validación del lado del servidor ocurre en el backend y es necesaria para proteger el sistema.

2. ¿Por qué no es suficiente validar solo con HTML?

Porque HTML permite validaciones básicas, pero no siempre cubre reglas más específicas, como duplicados o formatos personalizados.

3. ¿Para qué sirve `localStorage`?

Sirve para guardar información en el navegador del usuario, incluso si se recarga la página.

4. ¿Qué riesgos tiene guardar información sensible en `localStorage`?

Que los datos quedan en el navegador y pueden ser vistos o manipulados. Por eso no se debe guardar información delicada allí.

5. ¿Qué es una expresión regular?

Es una regla o patrón que permite revisar si un texto cumple un formato, por ejemplo solo números o un correo válido.

6. ¿Qué significa UX?

UX significa experiencia de usuario, es decir, qué tan fácil y claro es usar un sistema.

7. ¿Qué es accesibilidad web?

Es diseñar páginas para que más personas puedan usarlas, incluyendo personas con discapacidad o con diferentes necesidades.

8. ¿Por qué los mensajes de error deben ser claros?

Porque ayudan al usuario a entender qué está mal y cómo corregirlo.

9. ¿Qué es una prueba manual de software?

Es una prueba realizada por una persona para verificar si una función trabaja como se espera.

10. ¿Qué significa depurar código?

Significa buscar, entender y corregir errores en un programa.

## Mini investigación aplicada

Formulario revisado: formulario de inscripción o contacto.

- Campos que solicita: nombre, documento, celular, correo, municipio, taller, horario y aceptación de términos.
- Validaciones que parece tener: campos obligatorios, formato de correo, números en celular, edad mínima y duplicados.
- Mensajes de error: indican qué campo debe corregirse.
- Qué mejoraría en su UX: mensajes más cortos, ejemplos visibles y ayudas antes de enviar.
- Qué datos podrían quedar mal si no se validan: correos falsos, celulares incompletos, documentos repetidos o nombres mal escritos.

## Producto esperado

La validación de formularios ayuda a evitar datos incorrectos y mejora la experiencia del usuario. Un formulario bien hecho debe indicar los errores de forma clara, proteger la integridad de la información y repetir las validaciones en backend cuando se use en un sistema real.
