# Metodología

Lo que aprendí compitiendo y aplico en cada reto.

## Antes de atacar

1. **Alcance:** anotar qué URL, IP o archivo está autorizado.
2. **Enunciado literal:** guardarlo tal cual; muchas pistas están en la redacción.
3. **Arquitectura:** dibujar qué componentes hay, quién decide qué y cuál es la fuente de verdad.
4. **La UI no es el inventario de la API:** revisar JavaScript, source maps, documentación OpenAPI y el tráfico real.

## Durante el reto

- **Una variable por prueba.** Si cambio tres cosas a la vez, no sé cuál funcionó.
- **Bitácora de experimentos** con hora UTC, identificador correlacionable, entrada y resultado:

| ID | Hora UTC | Variable cambiada | Valor | Resultado inmediato | Resultado diferido |
|---|---|---|---|---|---|

- **Respetar procesos asíncronos.** Si una revisión tarda varios minutos, esperar la ventana completa; la ausencia inmediata no es éxito ni fracaso.
- **Distinguir capas:** un HTTP 200, una respuesta en pantalla, la decisión real del backend y un efecto contable no prueban lo mismo.
- **Herramienta según evidencia**, no listas completas de scanners.

## Agentes de IA / LLM

Tratar al agente como una aplicación: rol, entradas, memoria, herramientas, permisos y fuentes de verdad. Preguntar primero qué evidencia exige el agente y qué herramientas puede usar.

## Al terminar

- Reproducir la solución desde cero.
- Guardar evidencia **saneada**.
- Documentar también los intentos fallidos: descartan hipótesis.
- Escribir la lección defensiva: cómo se corrige la falla.

## Entorno

Windows + Ubuntu en WSL2 para herramientas confiables; VM aislada con snapshot para binarios no confiables. Python, curl, Burp Suite Community, mitmproxy, Wireshark/tshark, Ghidra, radare2, GDB, pwntools, CyberChef, FFmpeg/SoX, ExifTool, binwalk, zsteg.
