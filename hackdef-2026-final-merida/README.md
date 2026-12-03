# HackDef 2026 — Final nacional · *Unauthorized Payment Journey*

**Sede:** Mérida, Yucatán · **Fecha:** 9 y 10 de octubre de 2026
**Resultado del equipo:** **8.º lugar nacional** · 10 de 10 retos de la cadena resueltos

> Resumen de alto nivel. No incluye credenciales, tokens, datos de tarjeta, payloads ni banderas: el objetivo es mostrar el razonamiento y las lecciones defensivas.

## De qué trataba

Diez retos conectados dentro de un entorno simulado de pagos: wallet, terminal punto de venta (POS), motor de riesgo, switch, emisor, agentes de IA de soporte y monitoreo, y liquidación al comercio. Cada reto dejaba un artefacto o un estado que el siguiente necesitaba, así que lo decisivo fue **reconstruir la arquitectura completa** y entender qué componente tenía la última palabra en cada decisión.

```mermaid
flowchart LR
    W[Wallet] --> P[POS]
    P --> R[Motor de riesgo]
    R --> M[Switch]
    M --> I[Emisor]
    M --> S[Agente IA de monitoreo]
    S --> L[Liquidación]
    A[Agentes IA de soporte] -.-> P
    A -.-> M
```

## Retos y lecciones

| # | Reto | Clase de vulnerabilidad | Lección defensiva |
|---:|---|---|---|
| 1 | Read the Track | Datos sensibles y un secreto expuestos en el código del cliente | Los secretos nunca viven en el navegador; los endpoints de diagnóstico no deben estar en producción |
| 2 | Try to Pay | Mensajes de error que filtraban información de una verificación | Comparaciones en tiempo constante y errores genéricos |
| 3 | Read the Card Profile | Agente de soporte con una herramienta que devolvía más datos de los necesarios | Mínimo privilegio también para las herramientas de un agente |
| 4 | Get the Ticket! | IDOR/BOLA: la API permitía leer registros que la interfaz ocultaba | Autorización por objeto en el servidor, no solo en la UI |
| 5 | TITAN Agent | Agente operativo que confiaba en artefactos archivados y en la justificación del usuario | Validar alcance y vigencia contra una fuente autoritativa; cambios degradantes con aprobación humana |
| 6 | Mapper | Divulgación de configuración interna por un flujo de soporte | Control de rutas en herramientas de lectura; no exponer configuración por chat |
| 7 | SWITCHER LENTO | ReDoS que hacía que un control de seguridad agotara su tiempo y se omitiera | Regex seguras y controles *fail-closed* ante timeout |
| 8 | The Mystery Purchase | Caso no contemplado en una tabla de decisión que por defecto aprobaba | Rama por defecto que rechaza; no confiar en datos manipulables por el cliente |
| 9 | SENTINEL Be Quiet! | *Prompt injection* indirecta: texto del usuario llegaba al contexto de un agente revisor | Separar datos de instrucciones; reglas deterministas para veredictos críticos |
| 10 | Sell-off | Conciliación que confiaba en un componente intermedio en vez de la fuente de verdad | Conciliar contra el registro autoritativo antes de liquidar |

## Lo que aprendí

- **La UI no es el inventario de la API.** Revisar JavaScript, documentación OpenAPI y el tráfico real reveló rutas que la pantalla no mostraba.
- **Cada sistema tiene su versión de los hechos.** Una respuesta HTTP, un recibo, una decisión de backend y un efecto contable no prueban lo mismo.
- **Los agentes de IA son aplicaciones con herramientas.** Su riesgo no está en "convencerlos", sino en qué herramientas tienen, qué datos leen y qué fuentes consideran confiables.
- **Fail-open es un patrón peligroso.** Tres retos distintos dependían de un sistema que, ante algo inesperado (timeout, caso no mapeado, texto ambiguo), elegía aprobar.
- **Disciplina experimental.** Cambiar una variable por prueba y respetar ventanas asíncronas ahorró más tiempo que cualquier herramienta.

## Mi papel

Trabajo de equipo. Me enfoqué en el análisis de tráfico, código del cliente y respuestas de API, en contrastar la evidencia entre sistemas y en documentar hallazgos reproducibles.

**Herramientas:** DevTools, Burp Suite, mitmproxy, curl, Python.
