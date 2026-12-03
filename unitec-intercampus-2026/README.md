# Intercampus UNITEC de Hacking Ético 2026

**Sede:** UNITEC Campus Sur · **Fecha:** 19 de noviembre de 2026
**Resultado del equipo:** **2.º lugar intercampus**

> Resumen de alto nivel. No se redistribuyen los archivos de los retos ni se publican banderas.

## Retos por categoría

| Categoría | Retos | Enfoque |
|---|---|---|
| **Esteganografía** | Cámara fantasma · Triple Ilusión Racing · Análisis forense en los PITS · Bloques Indiscretos | Separar canales de color y planos de bits, comparar imágenes, combinar capas con XOR, leer QR |
| **Forense de audio** | Echoes in the Pits | Dividir la señal en ventanas y detectar ecos con análisis cepstral; validar con CRC |
| **Redes / PCAP** | Telemetry · Phantom Packet | Filtrar paquetes relevantes en Wireshark/tshark, ordenar fragmentos y reconstruir datos ocultos en campos de cabecera y DNS |
| **Codificación y cripto** | Operation Matryoshka · Formula HEX | Automatizar capas anidadas (ZIP, Base64, hex, XOR) y verificar integridad |
| **Memoria** | Black Box · ECU Zero | Correlacionar procesos, conexiones y fragmentos; descartar registros inválidos |
| **Ingeniería inversa** | Back Engineering Pits · Ghost ECU Firmware · ECU16 · Paddock | Invertir la lógica de validación de binarios ELF y PE en Ghidra/radare2, descartando cadenas señuelo |
| **Web** | PitwaLogin | Inyección SQL en el laboratorio y descarte de señuelos en el panel |

## Lo que aprendí

- **Automatizar pronto.** Un script corto de Python que extrae, ordena y verifica (CRC, longitud, formato) es más confiable que hacerlo a mano.
- **Desconfiar de lo obvio.** Varios retos incluían banderas señuelo; la respuesta correcta salía de seguir la ruta real de validación, no de buscar cadenas.
- **Verificar antes de enviar.** Los checksums incluidos en los propios retos sirvieron para confirmar cada resultado.

**Herramientas:** Python, Wireshark/tshark, Ghidra, radare2, GDB, CyberChef, zsteg, ExifTool, binwalk, SoX/FFmpeg, GPG.
