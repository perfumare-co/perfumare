# Simulacro: ecosistema completo en un VPS con privacidad

> Plan técnico para mover **Nova + Hermes + wa_bots + tienda Perfumare** del Mac a un
> servidor privado (VPS) en la nube, todo en contenedores Docker, con acceso privado
> vía Tailscale. Documento de simulacro: nada se instala aún; cada sección dice qué
> existe hoy en el Mac y en qué se transforma.

Fecha: 2026-11-16 · Basado en el inventario real del Mac (no en suposiciones).

---

## 1. Regla de oro del traslado

**Todo lo que hoy corre en el Mac ya vive en contenedores o es portable:**

| Pieza hoy (Mac) | Cómo corre | Equivalente en VPS |
|---|---|---|
| Bur bujas Hermes (jeisson/milena/camila) | Docker (OrbStack), compose en `~/hermes-lab/clients/<x>/` | **Idéntico compose** con Docker Engine nativo |
| Bridge WhatsApp (Baileys) | `node bridge.js` + LaunchAgent | Contenedor `node:22-alpine` |
| Cerebro wa_bot | `python3 ~/bin/wa_bot` (solo stdlib) + LaunchAgent | Contenedor `python:3.12-slim` |
| Vigilante (revive procesos) | LaunchAgent `com.wa_bots.vigilante` → `vigilar.sh` | systemd en el host VPS (o `restart:` de compose + healthchecks) |
| Nova / puente_nova | `python3.12 ~/bin/puente_nova --demonio` + LaunchAgent | Contenedor `python:3.12-slim` |
| Tienda Perfumare | GitHub Pages (estático) | Se queda en Pages (gratis) o pasa al VPS con Caddy |
| Tailscale | App de escritorio | `tailscaled` en el VPS (una línea de install) |

**OrbStack no existe en Linux** — es solo la capa de Docker para Mac. En el VPS se usa
Docker Engine + docker compose plugin; los `docker-compose.yml` que ya existen se
reutilizan sin cambios (misma sintaxis). Lo que OrbStack hacía "solo" (red, DNS interno,
volúmenes), Docker nativo lo hace igual.

---

## 2. Mapa del ecosistema objetivo en el VPS

```
VPS (Hetzner/Hostinger, Ubuntu 24.04, 2 vCPU / 4–8 GB)
│
├─ ufw: solo SSH (22), 80/443 (tienda) y interfaz tailscale0. Nada más expuesto.
├─ tailscaled → el VPS entra a tu tailnet (acceso privado desde el Mac/celular)
│
├─ Docker (Engine + compose) ── 3 redes por cliente, burbuja aislada:
│
│   Burbuja "milena" (ejemplo; jeisson y camila replican igual):
│   ┌────────────────────────────────────────────────────────────┐
│   │ red hermes-milena-int (internal: true — SIN internet)      │
│   │   agente ── litellm ── chat(open-webui) ── pg ── qdrant    │
│   │ red hermes-milena-net (salida): SOLO litellm → api.z.ai    │
│   │                                                            │
│   │ wa-bridge (Baileys) ── wa-cerebro (wa_bot)                 │
│   │   │ sesión: volumen wa-session                             │
│   │   └─ catálogo: volumen catalogo (CSV)                      │
│   └────────────────────────────────────────────────────────────┘
│
├─ nova-puente (contenedor python, habla por ntfy HTTPS)
├─ caddy (opcional: sirve la tienda + proxy al chat por tu dominio)
└─ systemd: vigilante.sh (revive contenedores caídos, como en el Mac)
```

### Puertos (todos publicados SOLO en 127.0.0.1 o en la red interna)

| Puerto | Servicio | En el Mac hoy | En el VPS |
|---|---|---|---|
| 3100/3103 | wa-bridge jeisson/milena | 127.0.0.1 | sin publicar (el cerebro va por red interna) |
| 4101/4102/4103 | litellm por burbuja | 127.0.0.1 | 127.0.0.1 (métricas) — el agente va por red interna |
| 3011–3013 | open-webui por burbuja | 127.0.0.1 (túnel Hermes) | 127.0.0.1 + `tailscale serve` o Caddy con auth |
| 5433–5435 / 6334–6336 | pg / qdrant | 127.0.0.1 | sin publicar salvo necesidad puntual |
| 80/443 | tienda Perfumare | GitHub Pages | Caddy (solo si se mueve del Pages) |

---

## 3. El compose del VPS (burbuja completa, ejemplo milena)

Archivo único `~/vps/milena/docker-compose.yml` — fusiona la burbuja Hermes que ya
existe (`~/hermes-lab/clients/milena/docker-compose.yml`, sin cambios) con los dos
servicios nuevos de WhatsApp. Lo nuevo respecto del Mac: **bridge y cerebro dejan de
ser procesos sueltos y pasan a contenedores**.

```yaml
name: hermes-milena

services:
  # ---------- WhatsApp (antes procesos LaunchAgent) ----------
  wa-bridge:
    image: node:22-alpine
    container_name: wa-milena-bridge
    restart: unless-stopped
    working_dir: /bridge
    # copia del repo hermes-agent/scripts/whatsapp-bridge (package.json instalado en imagen)
    command: node bridge.js --mode bot --port 3100 --session /session
    environment:
      - WHATSAPP_ALLOWED_USERS=${WHATSAPP_ALLOWED_USERS}
      - WHATSAPP_DEBUG=0
    volumes:
      - ./wa-session:/session          # la sesión Baileys (¡secreto, chmod 700!)
      - ./bridge:/bridge:ro
    networks: [wa]                      # red interna, sin internet
    healthcheck:                        # sustituye al curl /health del vigilante
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3100/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  wa-cerebro:
    image: python:3.12-slim
    container_name: wa-milena-cerebro
    restart: unless-stopped
    # wa_bot es stdlib puro: se copia tal cual, sin pip install
    command: python /app/wa_bot
    working_dir: /app
    environment:
      - PYTHONUNBUFFERED=1
      - WA_BOT_CLIENTE=milena
      - WA_BOT_BRIDGE=http://wa-bridge:3100   # DNS interno de Docker, no 127.0.0.1
      - WA_BOT_CATALOGO=/data/catalogo.csv
      - WA_BOT_LITELLM=http://litellm:4000    # litellm de SU burbuja
      - WA_BOT_MODELO=glm-5.3-flash
      - WA_BOT_LITELLM_KEY=${LITELLM_MASTER_KEY}
      - WA_BOT_ADMINES=${WA_BOT_ADMINES}
    volumes:
      - ./catalogo:/data:ro
      - ../bin/wa_bot:/app/wa_bot:ro
    networks: [burbuja, wa]             # habla con bridge y con litellm, sin internet
    depends_on:
      wa-bridge: { condition: service_healthy }

  # ---------- Burbuja Hermes (idéntica a la del Mac) ----------
  agente:
    # … igual que ~/hermes-lab/clients/milena/docker-compose.yml …
  litellm:
    # … igual; es el ÚNICO con red de salida (api.z.ai) y la ZAI_API_KEY …
  chat:
    # … open-webui, publicado en 127.0.0.1:3013 …
  postgres:
    # … igual, volumen ./data/pg …
  qdrant:
    # … igual, volumen ./data/qdrant …+

networks:
  burbuja:
    name: hermes-milena-int
    internal: true
  wa:                                   # nueva: bridge+cerebro, aislados de internet
    name: wa-milena-int
    internal: true
  salida:
    name: hermes-milena-net
```

Cambios conceptuales respecto del Mac (los tres importan):

1. **`WA_BOT_BRIDGE` apunta al nombre DNS del contenedor** (`http://wa-bridge:3100`),
   no a `127.0.0.1` — dentro de Docker cada contenedor tiene su loopback propio.
2. **El cerebro usa la `LITELLM_MASTER_KEY` de la burbuja** contra su litellm interno:
   la clave Z.ai real (`ZAI_API_KEY`) vive solo en litellm, igual que hoy. Con el
   `max_budget: 50` de `litellm-config.yaml`, el gasto del bot queda topeado.
3. **Los catálogos CSV son volúmenes montados read-only**: actualizar precios =
   editar el CSV en el host y `docker restart wa-cerebro` (el cerebro solo recarga al
   arrancar, igual que en el Mac).

### Nova

El puente Nova es un solo contenedor más, con su propio compose:

```yaml
services:
  nova-puente:
    image: python:3.12-slim
    restart: unless-stopped
    command: python /app/puente_nova --demonio
    environment:
      - PYTHONUNBUFFERED=1
    volumes:
      - ./puente_nova:/app/puente_nova:ro   # copia de ~/bin/puente_nova (stdlib puro)
      - ./data:/data:ro                      # espejo de ~/perfumeria-catalogo/data
    networks: [salida]                       # solo necesita HTTPS a ntfy.sh
networks:
  salida: {}
```

Sus LaunchAgents (`com.jarvis.puente-nova`, `com.jarvis.renovar-perfil`) no se
migran: el `restart: unless-stopped` de compose ya revive el contenedor, que es
exactamente lo que hacía el LaunchAgent con `KeepAlive`.

---

## 4. Vigilante: qué se simplifica

El `vigilar.sh` del Mac hacía tres cosas. En el VPS cada una tiene reemplazo nativo:

| vigilar.sh hacía | En el VPS |
|---|---|
| Revivir cerebro/bridge si morían | `restart: unless-stopped` de Docker (automático) |
| Detectar bridge no-conectado (`curl /health`) | `healthcheck` del compose (arriba) |
| Regla 5: si el bridge reinicia, matar el cerebro | `depends_on: condition: service_healthy` + este truco: si el bridge se cae, el healthcheck falla y Docker lo marca unhealthy; el cerebro sigue vivo pero su poll a `/messages` es instantáneo y re-intenta — aun así, por la regla 7 del README (dormir 1 s entre polls) no se vuelve hot-loop. Si se quiere el comportamiento exacto del Mac, un timer systemd de 60 s que haga `docker restart wa-cerebro` si el bridge estuvo unhealthy. |

Lo único que **ninguna automatización resuelve** (igual que hoy): si la sesión de
WhatsApp caduca, hay que escanear el QR a mano (§7).

---

## 5. Privacidad: el diseño en 5 capas

1. **Burbujas de red**: cada cliente tiene su red `internal: true`. El agente de
   Hermes no tiene internet ni ve otras burbujas; solo litellm sale (a `api.z.ai`).
   El wa-bridge/cerebro de cada cliente igual: red propia, sin salida.
2. **Secretos centralizados**: un `.env` por burbuja (chmod 600, jamás en git) con
   `ZAI_API_KEY`, `LITELLM_MASTER_KEY`, `PG_PASS`, `WHATSAPP_ALLOWED_USERS`. Los
   contenedores no llevan claves en su definición; las sesiones de WhatsApp
   (`wa-session/`) son la corona: volumen sin publicar, backup cifrado.
3. **Firewall ufw**: `allow 22` (mejor con clave SSH, password desactivado),
   `allow 80,443` solo si la tienda va en el VPS, y **todo lo demás denegado**.
   Los servicios de Docker publican únicamente en `127.0.0.1:`, así ni siquiera
   un error de ufw los expone.
4. **Tailscale como única puerta de administración**: el VPS entra al tailnet; para
   usar open-webui o ver métricas de litellm desde el celular/Mac:
   - Opción A (recomendada): `tailscale serve` publica el chat del inquilino solo
     dentro del tailnet, con HTTPS y sin abrir puertos.
   - Opción B: publicar el puerto en la IP de tailscale0 y ufw permite solo desde
     `100.64.0.0/10`.
5. **Presupuesto como última barrera**: el `max_budget` de litellm (USD/mes) y una
   tarjeta de débito virtual por inquilino: si algo se compremete, el techo de
   pérdida es el saldo de la tarjeta.

---

## 6. Qué se gana y qué cambia vs el Mac

**Se gana**: 24/7 real (el Mac duerme/se cierra), IP estable, sin depender del
equipo de casa, respaldo fácil (snapshot del VPS), y la tienda puede pasar a
dominio propio (`perfumare.com`) con SSL automático.

**Cambios a la operación diaria**:

| Tarea | En el Mac | En el VPS |
|---|---|---|
| Ver logs del bot | `tail ~/.wa_bots/*-bot.log` | `docker logs -f wa-milena-cerebro` |
| Cambiar precio en catálogo | editar CSV + matar/relanzar cerebro | editar CSV + `docker restart wa-milena-cerebro` |
| Sincronizar hoja Google | `sync_sheets.py` local | contenedor o cron del host con el venv gspread |
| Nueva burbuja | `~/hermes-lab/nuevo-cliente.sh` | mismo script (funciona igual en Linux; solo ajustar `sed -i` sin sufijo) |
| Admin desde el celular | — | open-webui por `tailscale serve` |

---

## 7. Plan de despliegue (el simulacro, paso a paso)

**Etapa 0 — VPS base** (1 hora)
1. Crear VPS: Hetzner CX22 (2 vCPU/4 GB, ≈ $22–28k COP/mes; con las 3 burbujas +
   wa_bots mejor CX32/8 GB). Ubuntu 24.04, SSH por clave.
2. `apt install docker.io docker-compose-plugin ufw tailscale` + `tailscale up`.
3. ufw: permitir 22, 80, 443 y tailscale0. Verificar `docker ps` vacío.

**Etapa 1 — burbuja milena** (1 hora)
4. Copiar `~/hermes-lab/clients/milena/` (sin `data/`) por `scp`/`tailscale file`.
5. `docker compose up -d` → 5 contenedores (agente, litellm, chat, pg, qdrant).
6. Probar litellm: `docker exec` con curl a `http://127.0.0.1:4103/v1/models` con la
   master key.

**Etapa 2 — WhatsApp en contenedor** (1 hora + QR)
7. Copiar `bridge/` (del repo hermes) y `wa_bot`; crear los servicios
   `wa-bridge`/`wa-cerebro` del compose de arriba.
8. Arrancar SOLO el bridge; el QR sale en `docker logs wa-milena-bridge`. En VPS sin
   pantalla: copiar el PNG generado con `gen_qr.py` vía `tailscale file cp` al
   celular y escanearlo (Ajustes > Dispositivos vinculados).
9. `docker compose up -d` completo → enviar "menu" desde el teléfono de Milena.

**Etapa 3 — Nova + tienda** (30 min)
10. Contenedor nova-puente con el espejo de `perfumeria-catalogo/data`.
11. Decidir tienda: queda en GitHub Pages ($0) o Caddy en el VPS apuntando
    `perfumare.com` al build estático de `~/milena` (con Cloudflare delante).

**Etapa 4 — blindaje** (30 min)
12. Snapshot inicial del VPS. Backups: `wa-session` y `data/pg` a cifrado (restic o
    tar+age a tu NAS/Mac por Tailscale) — el resto se reconstruye del repo.
13. Timer systemd del vigilante (opcional, §4). Monitoreo mínimo: contenedor
    healthchecks + ntfy (canal existente) si algo queda `unhealthy`.

**Piloto recomendado**: replicar primero SOLO la burbuja de milena + su wa_bot
(catálogo 3.840), dejar 1 semana estable, y recién después migrar jeisson (que hoy
es el bot en producción con allowlist abierta).

---

## 8. Costos del simulacro (COP, coherente con propuesta v2)

| Concepto | Mensual |
|---|---|
| Hetzner CX22 (para 1 burbuja + bot) | ≈ $22–28.000 |
| Hetzner CX32 (3 burbujas + bots + tienda) | ≈ $45–55.000 |
| Dominio `perfumare.com` | ≈ $4.200 (prorrateo de ~$50.000/año) |
| Cerebro (Z.ai por litellm, plan Lite promo) | ≈ $12.000 |
| Tailscale (plan personal, 3 usuarios) | $0 |
| **Total escenario recomendado** | ≈ **$60–90.000/mes** |

Falla en un solo punto y todo sigue: si Z.ai se cae, el bot responde precios/stock
del CSV (consulta 1, sin LLM). Si el VPS se cae, la tienda de Pages sigue viva y el
QR de WhatsApp se re-vincula en un VPS nuevo restaurando el snapshot.

---

### Riesgos conocidos (del inventario real)

- **Baileys en Docker**: la sesión es sensible a cambios de IP frecuentes; en VPS con
  IP fija es *más* estable que en el Mac (que cambia de red al salir de casa).
- **`sed -i ''`** en `nuevo-cliente.sh` es sintaxis BSD: en Linux va `sed -i` sin
  sufijo — único cambio de código necesario en todo el ecosistema.
- **sync_sheets**: hoy usa un venv del Mac; en VPS, cron diario con un contenedor
  python+gspread o instalar el venv en el host.
- **El `NODE` path de vigilar.sh** (`~/hermes/tools/node-26.12.1-darwin-arm64`) es
  binario de Mac: irrelevante en VPS porque el bridge corre con imagen oficial
  `node:22-alpine`.
