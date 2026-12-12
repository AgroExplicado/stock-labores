# Stock y labores · Agro explicado

App gratuita para productores: stock de insumos y gasoil, labores por lote con costo automático,
margen estimado por lote, lluvias, equipo por campo con aprobación opcional, pesos o dólares,
exportación a Excel y funcionamiento sin señal (PWA).

- Frontend estático (GitHub Pages): `index.html`, `sw.js`, `manifest.json`.
- Datos en Supabase con Row Level Security: cada establecimiento solo ve lo suyo.
  En el código solo va la URL del proyecto y la clave publicable.
