# README-BoletinOficial
# Monitor del Boletín Oficial de la Ciudad de Buenos Aires

Flujo de n8n que consulta el boletín por API, verifica la fecha de edición y busca las siglas DGDCIV y UERESGP en los nombres de las normas. El equipo recibe un correo tanto cuando hay coincidencias como cuando la revisión del día termina sin novedades.

## Recorrido del flujo

```mermaid
flowchart TD
 A[Consulta a la API] --> B{¿Edición de hoy?}
 A -->|Falla tras los reintentos| F[Ejecución fallida]
 B -->|No| C[Fin sin correo]
 B -->|Sí| D{¿Coincidencias?}
 D -->|Sí| E[Correo con resultados]
 D -->|No| G[Correo sin novedades]
```

## Cómo probarlo en n8n

1. Descargá [workflow.json](./workflow.json) e importalo como flujo nuevo en una instancia de n8n con acceso a la API pública de la Ciudad.
2. Mantené la copia sin publicar. En ambos nodos de correo, seleccioná tu credencial SMTP y reemplazá el remitente y el destinatario por direcciones de prueba.
3. Ejecutá el flujo manualmente y revisá la salida de **Validar Fecha del Boletín**. Si preferís probarlo sin enviar correo, ejecutá los nodos hasta el formateador correspondiente e inspeccioná el asunto y el HTML.
4. Para programarlo, verificá la zona horaria de Buenos Aires. La expresión del archivo indica **lunes a viernes a las 10:30**, aunque el nombre del disparador menciona las 11.

## Ejemplos de comportamiento esperado

| Escenario | Resultado |
|---|---|
| Edición de hoy con dos coincidencias | Correo con fecha, cantidad y detalle de las coincidencias. |
| Edición de hoy sin coincidencias | Correo de revisión completada sin novedades para DGDCIV/UERESGP. |
| La API devuelve una edición anterior | El flujo se detiene antes de la búsqueda y del envío. |
| La consulta HTTP falla de manera persistente | Hasta tres intentos en total, separados por cinco segundos. Si se agotan, la ejecución falla antes del correo. |

Los escenarios describen la lógica del archivo exportado. La búsqueda por siglas cubre los nombres de las normas en las secciones procesadas y no equivale a una búsqueda de texto completo.
