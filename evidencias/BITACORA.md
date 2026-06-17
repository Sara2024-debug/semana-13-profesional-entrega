# Bitácora de aprendizaje

## Datos generales

- Nombre: Sara Nikol Salgado Villada
- Fecha: Semana 13
- Actividad: Taller práctico validación UX profesional
- Integrantes, si aplica: Trabajo individual

## 1. Exploración inicial

¿Qué entendiste del propósito del proyecto?

Respuesta:
Entendí que el proyecto busca practicar validaciones profesionales en un formulario web. El formulario no solo recoge datos, sino que revisa si la información está completa, si tiene el formato correcto y si ya existe un registro repetido.

## 2. Archivos revisados

| Archivo | Lo revisé | Qué entendí |
|---|---|---|
| `index.html` | Sí | Contiene la estructura del formulario y la tabla de registros. |
| `css/styles.css` | Sí | Define el diseño visual, colores, espacios y estados de error. |
| `js/data.js` | Sí | Guarda datos base como talleres, horarios y ejemplos. |
| `js/validators.js` | Sí | Contiene las reglas de validación del formulario. |
| `js/storage.js` | Sí | Maneja el guardado de registros en localStorage. |
| `js/ui.js` | Sí | Actualiza la interfaz, mensajes, tabla y estadísticas. |
| `js/app.js` | Sí | Conecta eventos, validaciones, guardado y acciones del usuario. |

## 3. Cambios realizados

| Cambio | Archivo | Por qué lo hice | Cómo lo probé |
|---|---|---|---|
| Cambiar edad mínima a 14 | `js/validators.js` | Para modificar una regla real de validación | Probé edad 13 y edad 14 |
| Bloquear correo de ejemplo | `js/validators.js` | Para evitar datos poco reales | Probé `ejemplo@correo.com` |
| Actualizar matriz de pruebas | `evidencias/MATRIZ_PRUEBAS.md` | Para documentar los resultados | Revisé los casos manualmente |

## 4. Errores encontrados

| Error | Posible causa | Solución aplicada |
|---|---|---|
| Edad 13 era aceptada inicialmente | Regla anterior permitía desde 13 | Se cambió la edad mínima a 14 |
| Correo de ejemplo podía pasar como válido | Tenía formato correcto, pero no era un dato real | Se agregó validación especial |
| Datos duplicados podían afectar la integridad | Documento, celular o correo repetido | Se probó la validación de duplicados |

## 5. Reflexión final

¿Qué aprendiste sobre validación de formularios?

Respuesta:
Aprendí que validar formularios es importante para evitar que el usuario guarde información incorrecta o incompleta.

¿Qué aprendiste sobre integridad de datos?

Respuesta:
Aprendí que la integridad de datos significa que la información debe ser confiable, correcta y útil.

¿Qué aprendiste sobre experiencia de usuario UX?

Respuesta:
Aprendí que los mensajes claros y las ayudas visuales hacen que el usuario entienda mejor qué debe corregir.
