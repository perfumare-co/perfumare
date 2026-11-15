# Investigación: Gemini 4 Hydrogen, consumo Z.ai/LiveKit/Nova/Hermes y plan de hosting

**Fecha**: 15 de noviembre de 2026 · **Autor**: generado por solicitud de Jeisson
**Video analizado**: `~/Downloads/fb_reel_4827330154254560.mp4` (17 min 14 s, 1280×720)
**Tasa de cambio usada (TRM 14-nov-2026)**: **1 USD = $3.316,70 COP**

---

## Parte 1 — Análisis del video: Google Gemini 4 Hydrogen

Presentación oficial (reel de Facebook) de **Gemini 4 Hydrogen**, posicionado como "el salto que todos esperaban" frente a Argon y Carbon.

### Ficha técnica anunciada
| Aspecto | Dato |
|---|---|
| Velocidad | 2,5X más rápido que la generación anterior |
| Alucinaciones | reducidas 5X |
| Contexto | 1.000.000 de tokens |
| Output | 300–500 tokens/segundo |
| Batching agéntico | SWE-SWEEPY nativo: 12% → 23% de aprovechamiento de tokens |
| Benchmarks agénticos | Agent Arena, HLE-Diamond, #5 global, 58,8% |

### Seguridad y control
- 81% menos extralimitación de permisos (overreach)
- 12X más resistente a ataques "indebidos" del prompt
- 96,7% de honestidad en respuestas
- 99,9% de legibilidad del chain-of-thought (auditable)
- 2,3X más resistencia a inyección de prompts
- <0,4% de falsos rechazos (no se vuelve paranoico)

### Orquestación (Antigravity)
- Orquestador con **HYDROGEN WORKER 1 y 2** en paralelo
- Router de dos niveles: elige el modelo exacto por tarea
- Consigna final: *"Orquesta el modelo exacto para cada tarea"*

### Precios anunciados (convertidos a COP)
| Concepto | USD / 1M tokens | COP / 1M tokens (TRM 3.316,70) |
|---|---|---|
| Entrada texto | $0,30 | **$995** |
| Salida texto | $3,00 | **$9.950** |
| Multimodal entrada | $1,50 | **$4.975** |
| Multimodal salida | $7,50 | **$24.875** |
| Ahorro por tarea | −62,5% (ej. $5.000/mes → menos) | — |

Nota del propio video: "3.8 Flash igual a Hydrogen" en tarifario — es decir, el modelo pequeño de la familia comparte precio.

---

## Parte 2 — Métricas de consumo reales del ecosistema

### 2.1 Z.ai (GLM) — este shell
Fuente: `jarvis_cuota_zai.py` + proxy glm52ultra en `127.0.0.1:8790`.

| Métrica | Valor |
|---|---|
| Pool de 5 h (plan Coding) | **17% consumido** (reinicia en ~3 h 35 min) |
| Cuota MCP mensual (plan Lite) | **78%** — renueva 4-dic-2026 |
| Detalle MCP | search-prime 50 / web-reader 20 / zread 8 (llamadas del mes) |
| Proxy visión (glm-4.6v) | 1.034 requests · 52,6 MB stream · 6 timeouts · uptime 322.664 s |
| Latencia pico proxy | 138.158 ms (p95 alto: fanout multimodal) |
| Modelo base del shell | glm-5.3 (GLM Coding Plan) |

### 2.2 LiveKit + Nova (telefonía de voz)
Fuente: `~/analisis-livekit-agents/` (informe-runtime.md, GUIA-NOVA.md), `~/hermes-lab/clients/jeisson/voz/`.

**Arquitectura**: Nova = AgentSession de LiveKit Agents 1.8.11 (Python 3.12). STT Deepgram nova-3 → LLM GLM (vía LiteLLM de la burbuja, `glm-5.3-flash`, presupuesto **$50 USD/mes** del inquilino) → TTS edge-tts `es-CO-SalomeNeural` (gratis).

| Componente | Coste USD | Coste COP |
|---|---|---|
| Deepgram nova-3 (STT) | ~$0,0043/min audio (≈$0,002/min conversación) | ~$14/min millón; ≈$6.633/hora de conversación real → ver nota |
| LLM GLM (turnos) | ~$0,001–0,003/min | $3.317–$9.950 por minuto-agente |
| TTS edge-tts | $0 (local) | $0 |
| **Total stack actual** | **≈$0,005–0,01/min** (≈$0,3–0,6/hora) | **≈$16.584–$33.167 por hora de llamada** |
| Por pregunta (1 turno) | < $0,003 | < $9.950 → ≈**$10.000 COP por consulta** |
| Con TTS de pago (Cartesia) | ~$0,01–0,02/min | ~$33.167–$66.334/min |

Nota: LiveKit Cloud (proyecto `jeins-perfumes-voice-agent-yweg00e1`) está en plan free/piloto; el coste real hoy son las APIs por minuto. SIP real (fase 3) sigue pendiente.

### 2.3 Hermes (agentes de WhatsApp)
- 6 clientes en `~/hermes-lab/clients/`: **camila, demo, jeisson, milena, nicolas, piter**
- Procesos vivos: whatsapp-bridge (node), browser_harness.daemon, photon sidecar, rea_worker (jeisson), puente_nova --demonio
- Nova atiende por voz; el puente_nova responde consultas de catálogo por ntfy; bridge Hermes manda push de DMs (vigilante).
- El consumo LLM de hermes pasa por LiteLLM de la burbuja (presupuesto $50/mes por inquilino compartido con Nova).

### 2.4 Gasto mensual estimado del ecosistema (hoy)
| Rubro | USD/mes | COP/mes |
|---|---|---|
| GLM Coding Lite (shell + proxies) | $18 | **$59.701** |
| LiteLLM burbuja (Nova + hermes) | $50 | **$165.835** |
| Deepgram (uso piloto, ~2 h/mes) | ~$0,60–1,20 | ~$2.000–4.000 |
| LiveKit Cloud | $0 (free) | $0 |
| **Total aprox.** | **~$69–70** | **~$228.500–230.000** |

---

## Parte 3 — Modelos que pueden correr "como este shell" (con proxies)

El patrón actual: **suscripción de coding (cuota de prompts) + proxy local que expone el modelo** (ej. glm52ultra :8790 → glm-4.6v; LiteLLM :4000 → glm-5.3-flash). Cualquier plan con API incluida sirve.

| Plan | Precio | Créditos 5 h / semana | En COP/mes |
|---|---|---|---|
| **GLM Coding Lite** (actual) | $18/mes | 2.000 / 10.000 | $59.701 |
| **GLM Coding Pro** | $80/mes | 12.000 / 60.000 | $265.336 |
| **GLM Coding Max** | $168/mes | 28.000 / 140.000 | $557.206 |
| Anual Lite/Pro/Max | −30% aprox. | — | desde $41.593/mes |

Los tres planes incluyen Vision, Web Search MCP, Web Reader MCP y Zread — el mismo stack de este shell. Los multiplicadores de crédito: (input + cached-input + output) / 10.000 por llamada.

**Recomendación**: mantener Lite para el shell personal y evaluar Pro solo si el pool de 5 h se satura con regularidad (hoy va al 17%); el cuello actual es la cuota MCP mensual (78%), no el pool.

---

## Parte 4 — Plan Hostinger VPS (dejar todo corriendo 24/7)

Precios Black Friday verificados el 15-nov-2026 (pago 24 meses, renovación después):

| Plan | Precio intro | Renovación | Specs | COP intro/mes | COP renov./mes |
|---|---|---|---|---|---|
| KVM 1 | $6,49/mo ($155,76 por 24 m) | $11,99/mo | 1 vCPU · 4 GB RAM · 50 GB NVMe · 4 TB | **$21.527** | $39.769 |
| **KVM 2** ⭐ | $8,79/mo ($210,96 por 24 m) | $14,99/mo | 2 vCPU · 8 GB · 100 GB · 8 TB | **$29.154** | $49.721 |
| KVM 4 | $12,99/mo ($311,76 por 24 m) | $28,99/mo | 4 vCPU · 16 GB · 200 GB · 16 TB | **$43.086** | $96.137 |
| KVM 8 | $25,99/mo ($623,76 por 24 m) | $49,99/mo | 8 vCPU · 32 GB · 400 GB · 32 TB | **$86.203** | $165.786 |

### Qué plan para qué servicio
- **KVM 2 (recomendado)**: whatsapp-bridge + puente_nova + agentes hermes (Node + Python cabe holgado en 8 GB). Corre el ecosistema entero excepto la voz.
- **KVM 4**: si además se corre Nova con TTS local (silero/piper) y fastembed — 16 GB cubren modelos embebidos + Qdrant.
- **KVM 1**: solo para el puente ntfy + webhooks (mínimo viable, $21.527 COP/mes).
- Nova por voz real (LiveKit + Deepgram) no depende de RAM: las APIs van por internet; el VPS solo hostea el contenedor del agente.

### Coste total anual proyectado (KVM 2 + stack actual)
| Rubro | USD/año | COP/año |
|---|---|---|
| Hostinger KVM 2 (24 m intro) | $105,48 | **$349.849** |
| GLM Coding Lite | $216 | $716.407 |
| LiteLLM burbuja | $600 | $1.990.020 |
| **Total año 1** | **~$921** | **~$3.056.276 (~$254.690/mes)** |

---

## Parte 5 — Podcast

El guion y el audio generado quedan en:
- Guion: `~/milena/docs/podcast-guion-metricas-2026-11-15.md`
- Audio (voz de Jeisson): `~/Music/podcast_jeisson_metricas_2026-11-15.m4a`

---

## Conclusiones

1. **Gemini 4 Hydrogen** barre en precio de entrada ($0,30/1M = $995 COP/1M) pero el ecosistema ya está comprometido con GLM; conviene vigilarlo como router de segundo nivel (la filosofía del video: modelo exacto por tarea).
2. El gasto real del ecosistema hoy es **~$70 USD/mes (~$230.000 COP)**, dominado por la burbuja LiteLLM ($50) — no por el shell.
3. Nova cuesta ≈**$10.000 COP por consulta** resuelta; rentable frente a una hora de trabajo humano.
4. Migrar a Hostinger KVM 2 cuesta **$29.154 COP/mes** (intro) y deja hermes + puente_nova + web 24/7 sin depender del MiniMac.
5. Siguiente paso natural: fase 3 de Nova (SIP trunk) para llamadas telefónicas reales desde el VPS.
