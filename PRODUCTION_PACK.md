# ELEVEN STEPS — production pack

Track: **TV Series with RTL — Klaus Störtebeker**. Cold open 60–90 s, 16:9, sin gore explícito, tono blockbuster.

> Regla crítica: toda imagen y todo vídeo deben generarse con modelos FLUX. Notebook solo vale como orquestador/editor **si llama a FLUX**; si usa otro generador para imagen o vídeo, la entry se penaliza o se descalifica. Audio, música, edición, color, keying y tracking pueden hacerse con otras herramientas.

## 1. Inputs que necesitas antes de generar

| Input | Para qué | Estado |
|---|---|---|
| Cuenta FLUX con créditos ($300) y API key / Playground | Generar keyframes y vídeo | Pendiente |
| Notebook con acceso a FLUX (no otro modelo) | Ejecutar los prompts | Pendiente |
| 3 referencias de personaje: capitán sin cabeza con capa roja, primer guardia, primer Likedeeler arrodillado | Consistencia con FLUX Kontext | Pendiente — se generan con prompt A0 |
| Paleta fija: acero gris `#5B6470`, barro `#3B2F26`, rojo capa `#8E2B24`, piel pálida `#C9A98A`, niebla `#D7D9D2` | Evitar deriva de color entre planos | Definida |
| Seed fijo por plano | Repetibilidad | Usar `seed=1847` para todos los keyframes |
| Música/audio (DAW, librería propia) | Tambor grave, gaviotas, viento, golpe de hacha | Pendiente — permitido fuera de FLUX |
| Poster frame 16:9 | Campo "Poster frame" del formulario | Pendiente — debe ser generado con FLUX |
| Enlace público a lo generado en FLUX (Playground/galería) | Campo "Link to anything generated" | Pendiente |

## 2. Character bible (pegar como prefijo en todos los prompts FLUX)

```
CONSISTENCY ANCHOR — ELEVEN STEPS: same headless captain in a worn dark leather jerkin and a faded crimson cloak, muddy boots, iron-gray sky over Hamburg harbor in 1400, wet cobblestones, Hanseatic cog ships in the background, cinematic 35mm grain, desaturated steel-and-mud palette, no text, no watermark, no modern objects, no extra limbs, no gore or blood spray, historical fiction, blockbuster scale.
```

## 3. Storyboard y prompts

### A0 — Referencia de personaje (generar primero, no va en el vídeo)
```
CONSISTENCY ANCHOR. Full-body portrait of a headless medieval sea captain standing in wet cobblestones, worn dark leather jerkin, faded crimson cloak, muddy boots, one hand scarred, iron-gray fog, Hanseatic ships behind, 35mm film still, no text, no blood, no gore, no watermark --ar 16:9
```
Guarda esta imagen como `captain_ref.png` y úsala como referencia en los siguientes planos con FLUX Kontext.

### Shot 1 — Establecimiento (0:00–0:12)
**Imagen:**
```
CONSISTENCY ANCHOR. Extreme wide shot of Hamburg harbor at dawn, 1400, wooden gallows on a raised platform, dense crowd of medieval citizens, Hanseatic cog ships with red-and-white banners, rain-slick cobblestones, low fog, iron-gray sky, cinematic 35mm, no text --ar 16:9
```
**Vídeo (6–8 s):**
```
Slow dolly forward through light rain toward the gallows, crowd shifting, banners moving in the wind, gulls crossing the gray sky, no dialogue, atmospheric tension, 24fps cinematic motion, consistent characters and light, no camera shake, no text
```

### Shot 2 — El hachazo (0:12–0:22)
```
CONSISTENCY ANCHOR. Medium close-up of the executioner raising an axe above the kneeling captain, blurred crowd in background, wet cobblestones, overcast light, tense stillness, no blood, no gore, no text --ar 16:9
```
**Vídeo:**
```
The axe swings down once, cut on the impact; head rolls into the mud out of frame, crowd gasps, shallow depth of field, no graphic detail, no blood spray, 24fps
```

### Shot 3 — El cuerpo se levanta (0:22–0:34)
```
CONSISTENCY ANCHOR. The headless captain in crimson cloak stands upright from the execution block, guards recoiling in shock, cape dripping rain, fog, 35mm still, no blood, no gore --ar 16:9
```
**Vídeo:**
```
The headless body rises slowly and takes one deliberate step forward; guards stumble backward, cloaks sway, camera holds steady at chest height, uncanny calm, no stutter, no floating feet
```

### Shot 4 — Los once (0:34–0:52) — plano clave del hook
```
CONSISTENCY ANCHOR. Eleven bound kneeling Likedeeler in rough wool cloaks, heads bowed, and the headless captain walking past them one by one across wet cobblestones, a guard with a lowered spear in foreground, dawn fog, no blood, no gore, no text --ar 16:9
```
**Vídeo:**
```
Slow lateral tracking shot following the crimson cloak as it passes the eleven men; each man raises his head as the captain goes by; the guard's spear lowers; wind and gulls; hold two seconds on the eleventh man, 24fps, continuity of faces and costumes
```

### Shot 5 — Silencio y decisión (0:52–1:05)
```
CONSISTENCY ANCHOR. Guard's hand lowering a spear, the crowd frozen, the captain's crimson cloak disappearing into harbor fog, Hanseatic ships in background, gray light, 35mm, no text --ar 16:9
```
**Vídeo:**
```
The spear lowers completely; the crowd parts silently; the cloak fades into fog; camera lingers on the eleven men, then cuts to black
```

### Shot 6 — Title card (1:05–1:12)
```
CONSISTENCY ANCHOR. Empty wet cobblestones with a single crimson cloak thread caught on a post, harbor fog, dawn light, cinematic still, no text --ar 16:9
```
Añade el título **ELEVEN STEPS / LIKEDEELER** en edición (no en FLUX, para evitar texto generado).

## 4. Ensamblado (fuera de FLUX, permitido)

- Editar en DaVinci Resolve o equivalente: 6 planos, cortes secos en el golpe de hacha y en el paso undécimo.
- Sound design: viento, gaviotas, golpe sordo, tambor grave; opcional voz en alemán: `Elf Männer. Ein Kapitän. Kein Kopf.` + subtítulos en inglés.
- Color: paleta definida arriba; grano 35mm ligero.
- Exportar máster 1920×1080 24fps y recorte 1080×1920 para vertical.
- Poster frame: usar el frame del Shot 4 (el más fuerte) exportado como PNG/JPG 16:9.

## 5. Qué falta para enviar (checklist real)

- [ ] Generar los 6 keyframes + vídeos con FLUX y guardar enlace público de la galería.
- [ ] Demo Video: subir el mp4 terminado al campo correspondiente.
- [ ] Poster frame: subir PNG/JPG del Shot 4.
- [ ] "Link to anything generated with FLUX": pegar URL de la galería/Playground.
- [ ] Asignar el track **TV Series with RTL** en proyecto (`Add Challenge`).
- [ ] Confirmar "How many will need credits" = 1 y email `fmayf130@gmail.com`.
- [ ] Completar los campos de texto con `SUBMISSION.md`.
- [ ] Backup video link (opcional): si tienes Drive/YouTube privado, ponlo; si no, dejar vacío.
- [ ] **Submit Now antes de Fri 11 Dec 17:59 GMT-06:00 (23:59 UK).**

No rellenes vídeo, póster ni enlaces con placeholders si puedes evitarlo: el jurado puntúa "Use of FLUX" y continuidad.
