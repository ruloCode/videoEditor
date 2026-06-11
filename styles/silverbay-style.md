# Estilo Visual — PH Silver Bay

Estilo específico del cliente PH Silver Bay (real estate, Panamá). Configurado desde la paleta oficial de marca (`assets/silverbay/Paleta de colores Silver Bay.pdf`) y el brief de guiones.

> **Concepto general:** premium, sobrio y cinematográfico. Inversionista exigente y desconfiado — nada de hype ni urgencia. Cifras claras dichas con seguridad. Ritmo con aire, push-ins lentos, motion suave. El dorado es el héroe, úsalo con moderación sobre base navy/crema.

---

## Paleta de colores (oficial)

| Nombre | Hex | Uso |
|---|---|---|
| **Navy profundo** | `#0C2333` | Fondo base, gradiente de oscurecido sobre fotos, fondo de cifras |
| **Dorado arena** | `#E2A554` | Cifras (héroe), acentos, línea de CTA, bullets activos, bordes |
| **Crema** | `#F4F1EB` | Texto principal sobre navy/foto |
| **Crema cálida** | `#E4DFDA` | Texto secundario, labels |
| **Teal** | `#126D76` | Acento secundario (diagramas, detalles) |
| **Gris claro** | `#D9D9D9` | Subtexto, líneas divisorias |

**Regla de uso:** el dorado `#E2A554` es el único color de acento fuerte. Máximo 1-2 elementos dorados por escena. El resto es crema sobre navy o sobre foto oscurecida.

---

## Tipografía

- **Títulos / texto en pantalla:** `Cormorant Garamond` (serif premium) o `Fraunces` — peso 600/700. Da el aire editorial/lujo inmobiliario.
- **Cifras grandes:** `Fraunces` 700 o `Cormorant Garamond` 700 — números grandes, elegantes.
- **Labels / subtítulos / CTA:** `Inter` 500/600 (sans, legible en móvil).

Cargar desde Google Fonts en cada HTML:
```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Cormorant+Garamond:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

### Escala (9:16 vertical, 1080×1920)
```css
--fs-hero:    clamp(40px, 8vw, 84px);    /* texto héroe / título de beat */
--fs-numero:  clamp(64px, 16vw, 140px);  /* cifra grande */
--fs-card:    clamp(22px, 4.5vw, 40px);  /* texto de card */
--fs-label:   clamp(15px, 3vw, 26px);    /* labels, subtexto */
--fs-sub:     clamp(20px, 4.5vw, 36px);  /* subtítulo inferior */
```

---

## Motion (suave / premium — del brief)

- **Entradas:** 0.5–0.7s, `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out suave). Nada de bounce/elastic.
- **Push-in / Ken Burns:** scale 1.0 → 1.08 muy lento durante todo el beat (zoom imperceptible, cinematográfico).
- **Cifras:** `popIn` contenido (scale 0.92 → 1.0 + fade), no rebote. Es el único acento "enérgico" permitido.
- **Transiciones entre beats:** corte limpio o fade corto. Ritmo con aire — nunca cortes frenéticos.
- **Subtítulo inferior:** fade-in simple 0.4s.

---

## Composición (9:16)

- Fondo: foto a pantalla completa con `object-fit: cover` + gradiente navy inferior para legibilidad:
  `linear-gradient(to top, rgba(12,35,51,0.95) 0%, rgba(12,35,51,0.4) 35%, rgba(12,35,51,0) 60%)`
- Grade premium sobre fotos: `filter: saturate(0.85) contrast(1.05) brightness(0.95);`
- **Texto héroe:** zona inferior (no centro), una o dos líneas, crema.
- **Cifras:** centradas o zona media, dorado con glow sutil `text-shadow: 0 0 40px rgba(226,165,84,0.35)`.
- **Subtítulo (voz en off):** banda inferior, centrado, crema sobre el gradiente.
- **CTA / logo:** cierre con fondo navy, logo centrado + botón WhatsApp.

---

## Reglas duras Silver Bay

- Nunca hype, urgencia agresiva ni "garantizado".
- Nunca tecnicismos ("yield", "cap rate") — lenguaje simple.
- Nunca fondo sólido que no sea navy `#0C2333`.
- Las cifras siempre con seguridad, grandes y limpias.
- Body siempre `width: 1080px; height: 1920px;` para este formato.
- Para escenas opacas (anuncio sin vídeo base): el fondo SÍ es opaco (foto o navy), no transparente.
