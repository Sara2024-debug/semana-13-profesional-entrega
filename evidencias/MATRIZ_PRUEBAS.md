# Matriz de pruebas manuales

Nombre: Sara Nikol Salgado Villada  
Actividad: Semana 13 - Formularios, UX e integridad de datos

| ID | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | ¿Pasó? | Evidencia |
|---|---|---|---|---|---|---|
| P01 | Enviar formulario vacío | Sin datos | Debe mostrar errores en campos obligatorios | Mostró errores en los campos obligatorios | Sí | captura_02_formulario_error.png |
| P02 | Nombre inválido | `Ana 123` | Debe rechazar números en el nombre | Mostró error de nombre | Sí | captura_02_formulario_error.png |
| P03 | Documento inválido | `12A` | Debe rechazar letras | Mostró error de documento | Sí | captura_02_formulario_error.png |
| P04 | Edad menor a la permitida | `13` | Debe rechazar por edad mínima de 14 | Mostró error de edad mínima | Sí | captura_02_formulario_error.png |
| P05 | Celular con letras | `300abc` | Debe rechazar letras | Mostró error de celular | Sí | captura_02_formulario_error.png |
| P06 | Celular corto | `300123` | Debe pedir 10 dígitos | Mostró error de celular | Sí | captura_02_formulario_error.png |
| P07 | Correo inválido | `correo.com` | Debe pedir formato válido | Mostró error de correo | Sí | captura_02_formulario_error.png |
| P08 | Municipio corto | `A` | Debe pedir mínimo 3 caracteres | Mostró error de municipio | Sí | captura_02_formulario_error.png |
| P09 | Registro correcto | Datos completos válidos | Debe guardar en tabla | Guardó en tabla | Sí | captura_03_registro_correcto.png |
| P10 | Registro duplicado | Mismo documento/correo/celular | Debe rechazar duplicado | Mostró error de duplicado | Sí | captura_04_duplicado.png |
| P11 | Exportar JSON | Clic en exportar JSON | Debe descargar archivo JSON | Descargó archivo | Sí | captura_05_exportacion.png |
| P12 | Exportar CSV | Clic en exportar CSV | Debe descargar archivo CSV | Descargó archivo | Sí | captura_05_exportacion.png |

## Conclusión de pruebas

Las pruebas permitieron comprobar que el formulario responde correctamente con datos válidos e inválidos. También aprendí que la validación no solo sirve para mostrar errores, sino para proteger la calidad de la información que se guarda en el navegador.
