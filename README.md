# CTF Writeups — Jael Mejía

Writeups saneados de competencias de ciberseguridad en las que participé con mi equipo. Explican el método, la evidencia y la lección defensiva de cada reto.

*Sanitized writeups from cybersecurity competitions. Each one covers the approach, the evidence and the defensive takeaway. Written in Spanish; summaries below in English.*

## Competencias

| Evento | Fecha | Resultado | Writeup |
|---|---|---|---|
| **HackDef 2026 — Final nacional**, Mérida, Yucatán | 9–10 oct 2026 | **8.º lugar nacional** · 10/10 retos | [hackdef-2026-final-merida](./hackdef-2026-final-merida/) |
| **Intercampus UNITEC de Hacking Ético**, Campus Sur | 19 nov 2026 | **2.º lugar intercampus** | [unitec-intercampus-2026](./unitec-intercampus-2026/) |

## HackDef 2026 — *Unauthorized Payment Journey* (EN summary)

A ten-challenge chain that followed a contactless payment from the wallet and POS through the acquirer's risk engine, the switch, the issuer, an AI fraud-monitoring agent and finally merchant settlement. Our team solved all ten. Topics: client-side secret exposure, information leaks in error messages, broken object-level authorization, LLM agents with over-privileged tools, fail-open security controls, ReDoS, indirect prompt injection and settlement reconciliation flaws.

## UNITEC Intercampus (EN summary)

Sixteen challenges across forensics, network traffic (PCAP/DNS), steganography, crypto, memory analysis, reverse engineering of ELF/PE binaries and web (SQL injection). Most were solved with small Python scripts that extract, order and verify data (CRC, XOR, Base32/Base64).

## Habilidades que muestran estos writeups

`Web/API security` · `Burp Suite` · `mitmproxy` · `OpenAPI recon` · `IDOR/BOLA` · `SQLi` · `ReDoS` · `LLM agent security` · `Prompt injection` · `Payment systems (POS, switch, issuer, settlement)` · `Wireshark/tshark` · `Steganography` · `Audio forensics` · `Ghidra` · `radare2` · `GDB` · `Python automation`

## Metodología

Ver [METODOLOGIA.md](./METODOLOGIA.md): cómo organizo un reto, registro experimentos y verifico resultados.

## Ética y alcance

- Todo se realizó dentro de entornos de competencia **autorizados**.
- No se publican credenciales, cookies, tokens, datos de tarjeta, payloads ni identificadores operativos del equipo.
- No se redistribuyen los archivos originales de los retos.
- Las banderas se omiten a propósito; el objetivo es mostrar el método.
- Los resultados son **de equipo**.
