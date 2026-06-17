# Informe final de entrega

## 1. Descripción del proyecto

Respuesta:
El proyecto es un formulario web profesional para registrar personas interesadas en talleres. Permite validar los datos, guardar registros en el navegador, evitar duplicados, mostrar estadísticas y exportar la información en JSON o CSV.

## 2. Cambios realizados

| Cambio | Archivo modificado | Explicación técnica |
|---|---|---|
| Edad mínima modificada a 14 | `js/validators.js` | Se ajustó la regla de validación para rechazar edades menores a 14. |
| Restricción para correo de ejemplo | `js/validators.js` | Se agregó validación para no aceptar `ejemplo@correo.com`. |
| Matriz y bitácora diligenciadas | `evidencias/` | Se documentaron pruebas, cambios y aprendizajes. |

## 3. Validaciones revisadas o mejoradas

Respuesta:
Se revisaron validaciones de nombre, documento, edad, celular, correo, municipio, taller, modalidad, horario, observaciones, aceptación de términos y duplicados. La validación modificada fue la edad mínima, que ahora exige 14 años.

## 4. Mejoras de UX

Respuesta:
Se mejoró la experiencia de usuario al mantener mensajes claros, resaltar campos inválidos, enfocar el primer error y mostrar un resumen en vivo del registro.

## 5. Pruebas realizadas

Respuesta:
Se probaron formularios vacíos, nombre inválido, documento con letras, edad menor a la permitida, celular con letras, correo inválido, registro correcto, registro duplicado y exportación de datos.

## 6. Evidencias anexas

1. captura_01_vscode.png
2. captura_02_formulario_error.png
3. captura_03_registro_correcto.png
4. captura_04_duplicado.png
5. captura_05_exportacion.png
6. captura_06_consola_limpia.png

## 7. Reflexión final

¿Qué harías para convertir este proyecto en una aplicación profesional con backend y base de datos?

Respuesta:
Para convertirlo en una aplicación profesional agregaría un backend que valide nuevamente los datos, una base de datos para guardar registros de forma segura, autenticación de usuarios, reportes administrativos y mejores controles de seguridad para proteger la información.
