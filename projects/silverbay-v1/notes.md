# silverbay-v1 — 2026-06-09

Video 1 PH Silver Bay — "Renta en dólares en el corazón financiero de Panamá".
Anuncio vertical 9:16 para captar inversionista colombiano (USD 150K+).

## Especificaciones
- Salida: `output/silverbay-v1_final.mp4` — 1080×1920, 30fps, H.264, ~37.4s, con voz en off (AAC).
- Voz en off: ElevenLabs, voz premade "Matilda" (XrExE9yKIg1WjnnlVkGX), eleven_multilingual_v2. DRAFT — acento estadounidense porque la cuenta es plan free (las voces latinas nativas Fernanda/Milena requieren plan de pago). Clips en input/silverbay/audio/vo/vo1..6.mp3.
- Cada beat se alargó para encajar su línea de voz (lead 0.4s + voz + ~0.7s cola). Duraciones: 4.4 / 5.9 / 7.3 / 6.5 / 5.7 / 7.6 s.
- Subtítulos quemados con la línea de VO en cada beat (sincronizados con la voz).
- Montaje con clips de vídeo reales + renders, Ken Burns y cifras animadas.
- Beat 1: clip aéreo real (1.mp4, seg 2-6). Beat 2: clip fachada 2-4.mp4 (seg 2-6) con transición a foto de cocina. Beat 3: clip ejecutivos 3.mp4 a vertical cover (sin marcos negros), estirado a 7.3s. Beat 5: render gemini h8 con transición (xfade) a gemini dj. Beats 4 y 6: fondos foto/render con Ken Burns.
- Para cambiar a voz latina nativa: regenerar vo1..6 con la voz deseada y re-mezclar (mux + concat) — no requiere re-renderizar el vídeo.

## Estilo aplicado
- Paleta oficial Silver Bay (`styles/silverbay-style.md`): navy `#0C2333`, dorado `#E2A554`, crema `#F4F1EB`/`#E4DFDA`, teal `#126D76`.
- Tipografía: Fraunces (serif premium) + Inter.
- Motion suave/premium, popIn solo en cifras.

## Beats (35s)
1. 0–4s  Apertura — CLIP AÉREO REAL del skyline de Panamá al atardecer (input/silverbay/video/1.mp4, recortado del seg 2 al 6 para evitar la marca de agua de los primeros 2s) + texto overlay "Renta en dólares, en la zona de bancos de Panamá." Compuesto vía overlay con alfa (beat_01_overlay.html) sobre el vídeo. El resto de beats son fotos con Ken Burns.

## Safe zones (Instagram Reels)
- Todos los títulos y subtítulos reubicados arriba del no-go inferior (230px) y dentro de márgenes laterales, lejos de la columna de botones derecha.
- Subtítulos a bottom ~280–300px; bloques de título con padding-bottom ~400–440px.
- Verificación en output/verify_safe/ (frames con overlay rojo=no-go, naranja=botones, amarillo=márgenes).
2. 4–10s Panamá usa el dólar — chips estabilidad.
3. 10–16s Marbella, Calle 50 — huéspedes todo el año.
4. 16–23s Cifras (popIn dorado): 8–10,5% / 70% ocupación / ~$3.600 mes.
5. 23–29s Doble renta — diagrama 1 apto → 2 rentas.
6. 29–35s Cierre — USD 150.000, preventa, logo + CTA WhatsApp genérico.

## Arquitectura de render
- No usa el compositing con alfa del kit (no hay vídeo base). Cada beat es escena HTML opaca full-frame.
- Render: `capture.cjs` (GSAP seek frame a frame, screenshots opacos, H.264 crf18, concat).
- Proyecto vivo en `skills/hyperframes/packages/studio/data/projects/silverbay-v1/` (symlink en `output/compositions/silverbay-v1`).

## Gaps / pendientes
- Sustituciones por falta de material: B3 "ejecutivos" → skyline; B6 "obra" → fachada oscurecida.
- Falta para versión final: voz en off (ElevenLabs), música (piano/cinematográfico), número real de WhatsApp.
- Pendientes de alcance: versión 4:5 para feed, Video 2 (63s).

## Lo que funcionó bien
- La paleta navy/dorado da look premium inmediato; las cifras en Fraunces dorado destacan sin saturar.
- HyperFrames studio no levantó limpio en :5190; la revisión visual se hizo con screenshots renderizados (modo `SHOT=1 node capture.cjs`).
