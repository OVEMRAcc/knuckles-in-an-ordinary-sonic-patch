# Contexto para Claude (leer primero)

Este repo tiene **dos cosas**:
1. El ROM hack "Knuckles in An Ordinary Sonic" (raíz del repo, no tocar salvo que se pida).
2. **`tesis/`**: la tesis de Mateo (Tecnicatura en Desarrollo de Videojuegos, Universidad de Mendoza). **Si el usuario habla de la tesis, empezá leyendo `tesis/README.md`, `tesis/PLAN.md` y las últimas entradas de `tesis/BITACORA.md`.**

## Resumen de la tesis
- Mateo se especializa en **arte 3D**. La programación no es su fuerte: explicale todo paso a paso, en español rioplatense.
- Defensa en **febrero de 2027** (fecha exacta por confirmar con el profe).
- El profe autorizó usar IA. Lo que anotó Mateo de la reunión: el entregable **no es un PDF**; es un **portfolio de artista** (ArtStation, Instagram, video con los juegos en los que participó, modelos insertados en un videojuego). Usar IA para potenciar los modelos pero **que no sea full IA: el ojo y la mano del artista tienen que notarse**. Hecho con entusiasmo y calidad final.
- Idea central: comparar **manual vs IA cruda vs híbrido (IA + retoque del artista)** sobre el mismo objeto, y defender qué hizo la IA y qué hizo él.
- Motor: **Unreal**. Estilo: **realista**. Base manual previa: **modelo de Mega Man X con varias armaduras** (high poly + retopo).
- Presupuesto: **$0** (herramientas gratis). Solo pagar un mes de algo si es imprescindible, y consultándolo antes.
- Rutina: ~2 h por día en semana, ~4 h el finde, y 10 min de bitácora al cerrar el día.
- **Del 13 al 23 de diciembre de 2026 Mateo viaja y trabaja solo con una notebook** (ver "Modo viaje" en `tesis/PLAN.md`).

## Reglas de trabajo
- Claude no puede abrir Blender ni Unreal con interfaz: escribe scripts (Python para Blender/Unreal), documentos y textos, y Mateo los corre en su máquina.
- Los modelos pesados (.blend, .fbx, .uasset) **no** van al repo (ver `tesis/.gitignore`); van a una nube. En el repo van bitácora, capturas, scripts, tablas y textos.
- Al terminar cada sesión: actualizar `tesis/BITACORA.md` y tildar `tesis/PLAN.md`, y commitear.
