# Instrucciones para Agentes de IA (Muse, Antigravity, etc.)

Este repositorio es el centro de trabajo colaborativo de **Emanuel (Ema)** y **José** para el proyecto **«Ema 365 (2027)»**: publicar **365 videos verticales (1 al día)** durante todo 2027 en **TikTok e Instagram Reels**, enfocado en **lifestyle, vlogs y marca personal**, con el objetivo de mantener constancia sostenible y crecer en seguidores.

---

## 1. Regla de oro al iniciar cualquier conversación

Antes de responder o proponer ideas, **siempre sigue este orden**:

1. **Sincroniza el repo** (si tienes acceso a terminal): ejecuta `git pull` para traer los últimos cambios de José o de Emanuel.
2. **Lee [ESTADO_ACTUAL.md](ESTADO_ACTUAL.md)** para saber en qué día del reto va Emanuel, qué decisiones están activas y cuáles son los siguientes videos pendientes.
3. **Consulta [01-estrategia/identidad-y-pilares.md](01-estrategia/identidad-y-pilares.md)** cuando necesites recordar su tono de voz, audiencia, diferenciador o los 4 pilares semanales.

---

## 2. Mapa del repositorio

- `README.md` — Visión general y checklist de arranque.
- `ESTADO_ACTUAL.md` — **Memoria viva del proyecto** (día actual, decisiones, banco de emergencia y próximos pasos). Actualizar al cerrar cada sesión importante.
- `GUIA_EMANUEL.md` — Guía sin tecnicismos con comandos en español que Emanuel puede pedirte.
- `01-estrategia/identidad-y-pilares.md` — Marca personal, audiencia, bio, 4 pilares y narrativa del Reto 365.
- `01-estrategia/plan-anual-2027.md` — Hoja de ruta Q1–Q4, temas estacionales y reglas anti-burnout.
- `02-sistema-produccion/flujo-semanal-365.md` — Regla 3-3-1 (baja/media/alta fricción), batching y banco de emergencia.
- `02-sistema-produccion/formatos-y-series.md` — 8 formatos repetibles y series fijas.
- `03-creacion/guia-hooks-y-guiones.md` — Fórmulas de ganchos (0–3 s), retención y CTAs.
- `03-creacion/plantilla-guion.md` — Plantilla base para guiones.
- `03-creacion/guiones/` — **Aquí se guarda cada guion individual** con formato `dia-001.md`, `dia-002.md`, ..., `dia-365.md` (evita conflictos en Git).
- `04-seguimiento/calendario-365-2027.csv` — Calendario maestro de publicación, estados y métricas por video.
- `04-seguimiento/revision-metricas.md` — Revisión semanal (15 min) y tablero mensual.

---

## 3. Cómo ayudar a Emanuel en el día a día

- **Sin tecnicismos de Git:** Emanuel está aprendiendo a usar este flujo. Cuando te pida *"guarda esto"*, *"sube mis cambios"* o *"actualiza el proyecto"*, encárgate tú de los comandos de Git (`git pull`, `git add`, `git commit -m "..."`, `git push`) y confírmale en español sencillo qué quedó guardado.
- **Un archivo por guion:** Al redactar o preparar el guion del Día X, créalo en `03-creacion/guiones/dia-XXX.md` (con 3 dígitos, ej. `dia-001.md`) usando [03-creacion/plantilla-guion.md](03-creacion/plantilla-guion.md).
- **Guiones naturales, no robóticos:** Escribe ganchos directos (primeros 3 segundos fuertes, sin *"hola chicos, el día de hoy..."*) y puntos clave cortos para que Emanuel hable natural frente a cámara.
- **Proteger la constancia (anti-burnout):** Si Emanuel llega cansado o con poco tiempo, proponle un video de **Baja Fricción** (10–20 min) o usar un video del **Banco de Emergencia** en lugar de presionarlo con una producción compleja.

---

## 4. Protocolo al cerrar cada sesión de trabajo

Cuando Emanuel termine de planear, guionizar o registrar avances:

1. Actualiza la fila correspondiente en `04-seguimiento/calendario-365-2027.csv` (columna `Estado`: `Pendiente` → `Guionizado` → `Grabado` → `Editado` → `Publicado`).
2. Actualiza `ESTADO_ACTUAL.md` con el último día trabajado, cualquier decisión nueva y el siguiente paso recomendado.
3. Si Emanuel pide guardar/subir los cambios, haz commit con un mensaje claro (ej. `Guion Dia 001 y actualizacion de estado`) y sube con `git push`.
