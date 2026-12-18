# Liturgia 2026

Página pública: https://elpadreroberto.github.io/liturgia2/

Laudes, Vísperas y Oficio son de diciembre de 2026 y enero de 2027. La Misa va de diciembre de 2026 a diciembre de 2027, con la Catena Aurea bajo cada evangelio. El menú de idioma marca español, latín, inglés, griego y hebreo en cualquier combinación. El botón de las líneas alterna interlineado y columnas.

## Carga

`index.html` y `app.js` traen solo el calendario y la interfaz. El rezo se pide al abrirlo:

- `data/office/2026-12-13.json`: Laudes, Vísperas y Oficio de un día.
- `data/misa/2026-12.json`: lecturas de la Misa de ese mes, también las misas de más (Acción de Gracias, Navidad).
- `data/misa-latin/2026-12.json`: el latín de esas lecturas, de diciembre de 2026 al 31 de diciembre de 2027. Se muestra junto al español con el menú de idioma.
- `data/catena/2026-12-13.json`: la Catena Aurea de esa misa.
- `data/shared/`: himnos, criterios, oraciones de la misa, prefacios y plegarias, preces, Rosario y Completas. Cada bloque se descarga la primera vez que hace falta.
- `data/shared/misa-latina.json`: latín de las oraciones, prefacios, plegarias y acción de gracias, del 26 de octubre al 31 de diciembre de 2026. El menú de idioma lo muestra junto al español, solo, o lo oculta, igual que en Laudes y Vísperas. Las preces y la oración de los fieles siguen en español.

Octubre de 2026 sigue en `data/office`, `data/misa` y `data/catena`, fuera del calendario. El calendario de las Horas es diciembre de 2026 y enero de 2027. El de la Misa empieza en diciembre de 2026.

Mientras llega el archivo se lee «Cargando…». `sw.js` guarda lo ya visto para abrirlo sin red y para que la visita siguiente arranque al momento. El contador de visitas no se consulta al entrar: solo al abrir «Visitas» en la Misa.
