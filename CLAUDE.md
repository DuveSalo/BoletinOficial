# CLAUDE.md — Agentes IA para n8n

> **Propósito**: Contexto operativo para que Claude Code genere, modifique y optimice workflows en una instancia de n8n conectada vía MCP.

---

## 1. Arquitectura

```
Prompt (lenguaje natural)
    → Claude Code (orquestador inteligente)
        → Skills (~/.claude/skills/) — conocimiento de n8n
        → MCP Server (npx n8n-mcp) — ejecución en la instancia
            → n8n (1,084 nodos · 2,709 plantillas)
```

**Conexión MCP** configurada en `.mcp.json` (raíz del proyecto):

| Variable | Valor | Nota |
|----------|-------|------|
| `MCP_MODE` | `stdio` | Obligatorio — evita errores de JSON parsing |
| `N8N_API_URL` | URL de la instancia | Sin trailing slash |
| `N8N_API_KEY` | API Key | Generada en Settings → API |
| `LOG_LEVEL` | `error` | Reducir ruido en producción |
| `DISABLE_CONSOLE_OUTPUT` | `true` | Evitar interferencia con stdio |

---

## 2. Skills Instaladas

Fuente: [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills) — 7 skills en `~/.claude/skills/` que se activan por contexto y se combinan sin conflictos.

### Tabla de Skills

| # | Skill | Se activa cuando… | Hace… |
|---|-------|--------------------|-------|
| 1 | **Expression Syntax** | Expresiones `{{ }}`, mapeo de datos | Sintaxis correcta, patrones comunes. **Gotcha**: datos de webhook están bajo `$json.body` |
| 2 | **MCP Tools Expert** ⭐ | Buscar nodos, crear/editar workflows | Guía experta sobre herramientas MCP. **Activar siempre primero** |
| 3 | **Workflow Patterns** | Diseñar flujos, elegir arquitectura | 5 patrones: webhook, HTTP API, database, AI agents, scheduled |
| 4 | **Validation Expert** | Errores de validación, fallos | Interpreta errores, maneja falsos positivos, ejecuta autofix |
| 5 | **Node Configuration** | Configurar nodos específicos | Propiedades dependientes de operación, parámetros condicionales |
| 6 | **Code JavaScript** | Lógica JS en nodos Code | `$helpers`, Luxon DateTime, acceso a items, `$env`, `$execution` |
| 7 | **Code Python** | Lógica Python en nodos Code | Subset de Python. **Sin librerías externas** (no pip install) |

### Orden de Composición (solicitudes complejas)

```
Workflow Patterns → identifica estructura
    MCP Tools Expert → encuentra nodos
        Node Configuration → configura cada nodo
            Expression Syntax → mapea datos entre nodos
                Code JS/Python → lógica personalizada
                    Validation Expert → valida resultado final
```

---

## 3. Herramientas MCP

Fuente: [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) — Servidor MCP con acceso a 537 nodos core + 547 community.

### 3.1. Descubrimiento de Nodos

| Herramienta | Uso |
|-------------|-----|
| `search_nodes` | Buscar nodos por keyword → devuelve lista con nombres técnicos |
| `get_node` | Detalle de un nodo. **Niveles**: `minimal` · `standard` · `full`. **Modos**: `info` · `docs` · `search_properties` · `versions` |

### 3.2. Validación

| Herramienta | Uso |
|-------------|-----|
| `validate_node` | Valida configuración de un nodo. **Modos**: `minimal` · `full`. **Perfiles**: `runtime` · `ai-friendly` · `strict` |
| `validate_workflow` | Valida workflow completo |

### 3.3. Gestión de Workflows

| Herramienta | Uso |
|-------------|-----|
| `n8n_create_workflow` | Crear workflow nuevo |
| `n8n_update_partial_workflow` | Actualización incremental (17 tipos de operación, incluye `activateWorkflow`) |
| `n8n_validate_workflow` | Validar workflow existente por ID |
| `n8n_autofix_workflow` | Auto-corrección de problemas comunes |
| `n8n_deploy_template` | Desplegar plantilla a la instancia |
| `n8n_workflow_versions` | Historial de versiones y rollback |
| `n8n_test_workflow` | Ejecución de prueba |
| `n8n_executions` | Gestión de ejecuciones (listar, consultar, cancelar) |

### 3.4. Plantillas

| Herramienta | Uso |
|-------------|-----|
| `search_templates` | Buscar plantillas. **Modos**: `keyword` · `by_nodes` · `by_task` · `by_metadata` |
| `get_template` | Obtener detalle completo de una plantilla |

### 3.5. Documentación

| Herramienta | Uso |
|-------------|-----|
| `tools_documentation` | Meta-documentación de todas las herramientas MCP |
| `ai_agents_guide` | Guía específica para workflows de agentes IA |

### 3.6. Métricas de Uso (referencia de tiempos)

| Patrón | Tiempo típico | Nota |
|--------|--------------|------|
| `search_nodes` → `get_node` | ~18s entre pasos | Secuencia de descubrimiento |
| `update_partial` → `validate` | ~23s pensando, ~58s corrigiendo | Ciclo edición-validación |
| `update_partial` (general) | ~56s entre ediciones | 99% tasa de éxito |

---

## 4. Nodos Disponibles — Referencia Rápida

> Para el listado exacto de la instancia, usar `search_nodes` vía MCP.

### Triggers
- `Manual Trigger` — pruebas y ad-hoc
- `Webhook` — eventos HTTP externos
- `Schedule Trigger` / `Cron` — ejecuciones programadas
- Triggers de apps — Slack, GitHub, Gmail, Stripe, etc.

### Control y Lógica
`IF` · `Switch` · `Merge` · `Split In Batches` · `Wait` · `Stop and Error` · `NoOp`

### Transformación de Datos
`Edit Fields (Set)` · `Item Lists` · `Date & Time` · `Code` · `Move Binary Data`

### HTTP y Webhooks
`HTTP Request` · `Webhook` · `Respond to Webhook`

### Archivos
`Read Binary File` · `Write Binary File` · `Spreadsheet File` (CSV/Excel) · `HTML Extract` · `XML`

### Integraciones Principales
- **Bases de datos**: Postgres, MySQL, SQLite, MongoDB, MS SQL
- **Cloud Storage**: S3, Google Drive, Dropbox
- **Mensajería**: Slack, Telegram, Discord, Twilio, Email (SMTP/IMAP)
- **DevOps/Productividad**: GitHub, GitLab, Jira, Notion, Airtable
- **APIs externas**: via `HTTP Request` + auth (Header, OAuth2, API Key)

---

## 5. Reglas de Generación

### 5.1. Principios

1. **Eficiencia** — Minimizar nodos redundantes. Reutilizar datos.
2. **Robustez** — Manejo de errores y reintentos donde corresponda.
3. **Claridad** — Nombres descriptivos en español. Comentarios en nodos complejos.
4. **Modularidad** — Sub-workflows cuando la complejidad lo requiera.

### 5.2. Estructura Obligatoria

Todo workflow debe tener estas capas:

```
┌─────────────┐
│   TRIGGER    │  Evento que inicia el flujo
├─────────────┤
│ PROCESAMIENTO│  Transformación, consultas, lógica condicional
├─────────────┤
│   ACCIÓN     │  Resultado final (envío, storage, notificación)
├─────────────┤
│ ERROR HANDLER│  Captura y gestión de fallos
└─────────────┘
```

### 5.3. Convenciones

- Nombres de nodos en **español descriptivo** (ej: "Filtrar facturas vencidas", no "IF1")
- Variables de entorno para credenciales y URLs — nunca hardcodear
- Comentarios obligatorios en nodos `Code` y lógica condicional compleja
- Prefijo del workflow: verbo en infinitivo (ej: "Procesar facturas entrantes")

### 5.4. Seguridad — REGLAS INQUEBRANTABLES

```
⛔ NUNCA editar workflows de producción directamente con IA
✅ Hacer copia del workflow ANTES de modificar
✅ Probar en entorno de desarrollo
✅ Exportar backups de workflows importantes
✅ Validar TODOS los cambios antes de activar
✅ Usar n8n_workflow_versions para rollback si es necesario
```

---

## 6. Flujo de Trabajo Operativo

### Secuencia estándar: prompt → workflow activo

```
1. Recibir solicitud en lenguaje natural
2. Activar skills relevantes (automático por contexto)
3. search_nodes        → encontrar nodos necesarios
4. get_node (standard) → obtener configuración detallada
5. n8n_create_workflow  → crear el workflow
6. n8n_validate_workflow → validar estructura
7. n8n_autofix_workflow  → corregir errores detectados
8. n8n_test_workflow     → ejecutar prueba
9. Activar workflow (si todo pasa) o reportar errores
```

### Secuencia de modificación: editar workflow existente

```
1. Obtener workflow actual (por ID)
2. Hacer backup con n8n_workflow_versions
3. n8n_update_partial_workflow → aplicar cambios incrementales
4. n8n_validate_workflow → validar
5. n8n_autofix_workflow → corregir si necesario
6. n8n_test_workflow → probar
7. Confirmar cambios o rollback
```

---

## 7. Prompt Engineering para Workflows

### Formato de Solicitud Óptimo

Al pedir un workflow, incluir:

| Campo | Descripción | Ejemplo |
|-------|-------------|---------|
| **Objetivo** | Qué debe lograr | "Procesar facturas automáticamente" |
| **Trigger** | Qué evento lo dispara | "Cuando llega un email con asunto 'Factura'" |
| **Entradas** | Datos de origen | "Archivos PDF adjuntos al email" |
| **Salidas** | Resultado esperado | "Datos en Postgres + notificación Slack" |
| **Integraciones** | Servicios involucrados | "Gmail, OCR, Postgres, Slack" |
| **Condiciones** | Reglas de negocio | "Solo facturas > $1000 USD" |

### Ejemplo Completo

```
Crear un workflow que:
- Se dispare cuando llega un email a Gmail con asunto que contenga "Factura"
- Extraiga los archivos adjuntos PDF
- Los procese con OCR para extraer monto, proveedor y fecha
- Almacene los datos extraídos en la tabla `facturas` de Postgres
- Si el monto > $1000, notifique por Slack al canal #contabilidad
- Si falla el OCR, envíe el PDF por email a contabilidad@empresa.com
```

---

## 8. Troubleshooting Rápido

| Problema | Causa probable | Solución |
|----------|---------------|----------|
| Error JSON parsing en MCP | `MCP_MODE` no es `stdio` | Verificar `.mcp.json` → `MCP_MODE: "stdio"` |
| Webhook no recibe datos | Datos bajo `$json.body` | Usar `{{ $json.body.campo }}` en expresiones |
| Validación falla con falso positivo | Nodo community no reconocido | Usar perfil `ai-friendly` en lugar de `strict` |
| Workflow no se activa | Falta trigger o hay error silencioso | `n8n_validate_workflow` → revisar warnings |
| `update_partial` no aplica | Operación incorrecta de las 17 disponibles | Consultar `tools_documentation` para opciones válidas |
| Nodo Code falla | Librería externa en Python | Python en n8n no soporta pip — usar JavaScript o HTTP Request |
| Timeout en ejecución | Batch demasiado grande | Usar `Split In Batches` con lotes de 50-100 items |

---

## 9. Glosario

| Término | Definición |
|---------|-----------|
| **Workflow** | Flujo de trabajo completo en n8n |
| **Nodo** | Unidad individual de acción (un paso del flujo) |
| **Trigger** | Nodo que inicia la ejecución |
| **Webhook** | Endpoint HTTP que dispara un workflow |
| **Credential** | Credencial almacenada para autenticación con servicios |
| **Expression** | Expresión dinámica `{{ }}` para acceder a datos entre nodos |
| **Sub-workflow** | Workflow invocado desde otro workflow (`Execute Workflow` node) |
| **MCP** | Model Context Protocol — puente Claude ↔ n8n |
| **Skill** | Conocimiento especializado de Claude para n8n |
| **Item** | Unidad de datos que fluye entre nodos (equivale a una fila) |
| **Binary Data** | Datos binarios (archivos) que se pasan entre nodos |
| **Pinned Data** | Datos de prueba fijados a un nodo para testing |

---

## 10. Créditos y Mantenimiento

- **n8n-skills** y **n8n-mcp**: Conceived by Romuald Członkowski — [aiadvisors.pl/en](https://www.aiadvisors.pl/en)
- Este archivo se actualiza conforme se incorporen nuevas capacidades
- Todo workflow generado debe probarse en la instancia antes de pasar a producción