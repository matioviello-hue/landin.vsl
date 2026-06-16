# Digitaliza tu Barbería — Matias Oviedo

## Archivos del funnel

| Archivo | Descripción |
|---|---|
| `vsl-landing.html` | Landing VSL principal con el video, testimonios y oferta |
| `agenda.html` | Página de agendamiento con Calendly embebido |
| `thank-you.html` | Confirmación post-booking con 3 pasos pre-llamada |

## Flujo del funnel

```
Anuncio / DM → vsl-landing.html → agenda.html → [Calendly confirma] → thank-you.html
```

El redirect a `thank-you.html` después de reservar es automático (Calendly dispara un evento que la página escucha).

## Imágenes requeridas

Colocá estos archivos en `C:\Users\Stefano\Downloads\` (carpeta padre):

| Archivo | Dónde aparece |
|---|---|
| `josue lezcano.jpg` | Testimonio 1 en VSL |
| `ezeacosta.jpg` | Testimonio 2 en VSL |
| `jefjef.jpg` | Testimonio 3 en VSL |
| `uriiba.jpg` | Testimonio 4 en VSL |
| `tymati.png` | Paso 2 de la thank-you page |

## Links configurados

- **Calendly:** https://calendly.com/matiovierro/sesion-de-consultoria-1-a-1-clon
- **Video VSL (Vimeo):** https://vimeo.com/1169674089
- **Video paso 1 (Google Drive, vertical):** https://drive.google.com/file/d/1dfehgj6OENLrk1c9pChHwn5llzjsnXum
- **Video paso 3 (YouTube):** https://youtu.be/C5-_lel1nzQ

## Estética

- **Color principal:** Bordo `#8B1A2F`
- **Color glow:** `#D44060` (con efecto neón en textos destacados)
- **Fondo:** `#080808`
- **Efectos:** scroll progress bar, hover spotlight en cards, animaciones de entrada con stagger, conteo animado de stats, glow flotante en backgrounds.
