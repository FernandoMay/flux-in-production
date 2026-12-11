# Cola de generación en FLUX Studio

Orden exacto para ejecutar en `https://flux.bfl.ai/studio/create` con la cuenta del programa. No saltar el paso 0: es la referencia de consistencia.

## Ajustes comunes

- Modelo imagen: **FLUX 3.1 Image** → forma **16:9** → calidad **Quality** → 1 imagen.
- Modelo vídeo: **FLUX 3.1 Video** → **720p** → longitud **Auto** → forma **16:9** → adjuntar referencia cuando se indique.
- Si la UI permite seed: `1847` en todos.
- Prefijo obligatorio en todos los prompts de imagen (pegarlo delante):

```
CONSISTENCY ANCHOR — ELEVEN STEPS: same headless captain in a worn dark leather jerkin and a faded crimson cloak, muddy boots, iron-gray sky over Hamburg harbor in 1400, wet cobblestones, Hanseatic cog ships in the background, cinematic 35mm grain, desaturated steel-and-mud palette, no text, no watermark, no modern objects, no extra limbs, no gore or blood spray, historical fiction, blockbuster scale.
```

## Paso 0 — Referencia de personaje (no va en el vídeo)

```
CONSISTENCY ANCHOR. Full-body portrait of a headless medieval sea captain standing in wet cobblestones, worn dark leather jerkin, faded crimson cloak, muddy boots, one hand scarred, iron-gray fog, Hanseatic ships behind, 35mm film still, no text, no blood, no gore, no watermark --ar 16:9
```

Guardar como `assets/captain_ref.png`. Adjuntarla como referencia en los planos 2–5.

## Planos 1–6

1. **Puerto**
```
CONSISTENCY ANCHOR. Extreme wide shot of Hamburg harbor at dawn, 1400, wooden gallows on a raised platform, dense crowd of medieval citizens, Hanseatic cog ships with red-and-white banners, rain-slick cobblestones, low fog, iron-gray sky, cinematic 35mm, no text --ar 16:9
```
Vídeo: `Slow dolly forward through light rain toward the gallows, crowd shifting, banners moving in the wind, gulls crossing the gray sky, no dialogue, atmospheric tension, 24fps cinematic motion, consistent characters and light, no camera shake, no text`

2. **Hachazo**
```
CONSISTENCY ANCHOR. Medium close-up of the executioner raising an axe above the kneeling captain, blurred crowd in background, wet cobblestones, overcast light, tense stillness, no blood, no gore, no text --ar 16:9
```
Vídeo: `The axe swings down once, cut on the impact; head rolls into the mud out of frame, crowd gasps, shallow depth of field, no graphic detail, no blood spray, 24fps`

3. **El cuerpo se levanta** (adjuntar `captain_ref.png`)
```
CONSISTENCY ANCHOR. The headless captain in crimson cloak stands upright from the execution block, guards recoiling in shock, cape dripping rain, fog, 35mm still, no blood, no gore --ar 16:9
```
Vídeo: `The headless body rises slowly and takes one deliberate step forward; guards stumble backward, cloaks sway, camera holds steady at chest height, uncanny calm, no stutter, no floating feet`

4. **Los once — frame del póster** (adjuntar `captain_ref.png`)
```
CONSISTENCY ANCHOR. Eleven bound kneeling Likedeeler in rough wool cloaks, heads bowed, and the headless captain walking past them one by one across wet cobblestones, a guard with a lowered spear in foreground, dawn fog, no blood, no gore, no text --ar 16:9
```
Vídeo: `Slow lateral tracking shot following the crimson cloak as it passes the eleven men; each man raises his head as the captain goes by; the guard's spear lowers; wind and gulls; hold two seconds on the eleventh man, 24fps, continuity of faces and costumes`

5. **Silencio** (adjuntar `captain_ref.png`)
```
CONSISTENCY ANCHOR. Guard's hand lowering a spear, the crowd frozen, the captain's crimson cloak disappearing into harbor fog, Hanseatic ships in background, gray light, 35mm, no text --ar 16:9
```
Vídeo: `The spear lowers completely; the crowd parts silently; the cloak fades into fog; camera lingers on the eleven men, then cuts to black`

6. **Title card**
```
CONSISTENCY ANCHOR. Empty wet cobblestones with a single crimson cloak thread caught on a post, harbor fog, dawn light, cinematic still, no text --ar 16:9
```
El título `ELEVEN STEPS / LIKEDEELER` se añade en edición, no en FLUX.

## Después de generar

1. Descargar keyframes a `assets/` y vídeos a `video/`.
2. Copiar la URL pública de la galería FLUX para el campo `Link to anything you have generated with FLUX`.
3. Exportar el frame del plano 4 como `poster.png` (16:9).
4. Ensamblar 6 planos en edición, añadir sonido y título; exportar `video/eleven-steps.mp4`.
5. Rellenar el formulario con `SUBMISSION.md` y enviar antes de las 17:59 GMT-06:00.
