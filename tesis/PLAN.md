# Plan semana por semana

Rutina: ~2 h por día en semana, ~4 h el finde. Al cerrar el día, 10 min de bitácora con capturas.
Marcar con `[x]` lo hecho.

## Base de partida
Modelo manual de **Mega Man X con varias armaduras** (high poly + retopo). Es la base de la comparación.

## Semana 1 (30/11 – 6/12): definir
- [ ] Pasar capturas/renders del modelo de X (high, low, wireframe) y conteo de triángulos
- [ ] Elegir **objeto de comparación** (candidatos: casco, buster o una pieza de armadura de X)
- [ ] Elegir **hero asset** realista (puede ser X mismo o una pieza hero) y juntar referencias
- [ ] Ordenar ArtStation e Instagram (cuentas, nombre, bio)
- [ ] Probar 3 generadores gratis con el mismo input (Hunyuan3D, TRELLIS, Tripo/Meshy free) y anotar resultados
- [ ] Crear carpeta en la nube con el espejo de `tesis/modelos/`
- **Entregable:** concepto cerrado + tabla de qué herramienta rinde mejor

## Semana 2 (7 – 13/12): experimento de comparación
- [ ] Generar con IA el objeto de comparación (versión **IA cruda**)
- [ ] Medir triángulos, UVs, topología, tiempo (completar `COMPARACION.md`)
- [ ] **Decisión:** ¿alcanzan las herramientas gratis? (si no, consultar antes de pagar nada)
- [ ] **Paquete de viaje:** subir todo a la nube y probar abrirlo en la notebook (ver Modo viaje)
- **Entregable:** comparación manual vs IA cruda

## Semana 3 (14 – 20/12): pipeline híbrido — MODO VIAJE (13–23/12)
- [ ] Concept del hero asset (imágenes con IA gratis + selección propia)
- [ ] Generar el mesh base con IA
- [ ] Empezar retopo en Blender (liviano, se puede en notebook)
- [ ] Mostrarle el avance al profe (captura o mensaje)
- **Entregable:** hero asset con retopo a medias

## Semana 4 (21 – 27/12): fiestas, 1 h por día
- [ ] Terminar retopo y UVs (vuelta del viaje el 23/12, volvés a la PC fija)
- **Entregable:** low poly con UVs limpias

## Semana 5 (28/12 – 3/1): texturizado
- [ ] Bake high → low
- [ ] Texturas PBR (Blender / ArmorPaint u otra gratis)
- **Entregable:** hero asset al 70%

## Semana 6 (4 – 10/1): terminar el hero
- [ ] Terminar texturas, renders y turntable
- **Entregable:** **pieza principal terminada**

## Semana 7 (11 – 17/1): props secundarios
- [ ] 2 props híbridos con el pipeline ya armado
- [ ] Scripts con Claude Code (UVs, exportación, chequeo de polígonos)

## Semana 8 (18 – 24/1): Unreal
- [ ] Importar todo, materiales, iluminación, cámara simple
- **Entregable:** escena funcionando en Unreal

## Semana 9 (25 – 31/1): CORTE DE PRODUCCIÓN
- [ ] Pulido, capturas, wireframes, breakdowns
- Lo que no esté, no entra.

## Semana 10 (1 – 7/2): portfolio
- [ ] ArtStation publicado, posts de Instagram
- [ ] Video reel 60–90 s (modelos + juegos de las jams)

## Semana 11 (8 – 14/2): defensa
- [ ] Presentación, ensayo (ver `DEFENSA.md`), colchón
- [ ] **Confirmar fecha exacta de defensa con el profe** (si cae a principios de febrero, comprimir semanas 10 y 11)

---

## Modo viaje (13 – 23 de diciembre, solo notebook)
**Antes de irte (semana 2):**
- Subir a la nube (Drive/Mega) los .blend, las referencias y los resultados de IA.
- Instalar Blender en la notebook y abrir un archivo de prueba.
- Clonar este repo en la notebook y abrir Claude Code ahí (`CLAUDE.md` le da todo el contexto).

**Qué hacer en la notebook (livianas):** retopo y UVs en Blender, concepts, bitácora, cuentas de ArtStation/Instagram, textos, scripts.
**Qué NO hacer en la notebook:** Unreal con escenas pesadas, bakes enormes, texturas 4K (esperar a volver).
**Al volver (23/12):** subir los avances a la nube y commitear la bitácora.
