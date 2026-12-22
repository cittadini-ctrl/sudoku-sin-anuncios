# Sudoku sin anuncios

Juego de Sudoku para celular, sin publicidad, en un solo archivo (`index.html`).

## Qué tiene

- 4 niveles: Fácil, Medio, Difícil y Experto. Cada tablero se genera al azar y tiene una sola solución.
- Notas, Deshacer, Borrar y Pista.
- Resaltado de fila, columna, cuadro y números iguales; los errores se marcan en rojo.
- Tema claro y oscuro, con botón para cambiarlo, y botón para silenciar el sonido.
- Efectos al completar una fila, una columna, un cuadro o un número, con combos.
- La partida se guarda sola en el navegador.

## Puntaje

- Cada número correcto suma 100 puntos. Si encadenás aciertos con menos de 10 segundos entre uno y otro, el combo multiplica ×1,25, ×1,5 y así hasta ×3.
- Cada error resta 50. Los números que pone una pista no suman.
- Completar una fila, columna o cuadro suma 150; completar un número, 100.
- Al terminar hay bonus de tiempo: 3 puntos por cada segundo por debajo del tiempo objetivo (Fácil 10 min, Medio 15, Difícil 25, Experto 40).
- De 1 a 3 estrellas. Tres estrellas es sin errores, sin pistas y dentro del tiempo objetivo.
- Top 10 de récords por nivel, con nombre, puntos, tiempo, errores y pistas.

## Dónde se guardan los récords

- **En claude.ai:** en la base de datos del artefacto. Los ve quien abra el juego con el link.
- **Instalado como app o abierto desde la web:** en Firebase Realtime Database, en la misma base de El Escondite (`el-escondite-d45b0`), dentro de la sección `sudoku`. Los ve todo el que tenga el juego.
- **Sin conexión:** el récord queda guardado en el celular y se sube solo cuando vuelve internet.

`database.rules.json` tiene las reglas de la base para los dos juegos: la sección `records` de El Escondite, sin cambios, y la nueva sección `sudoku`. Las reglas solo permiten crear récords nuevos (no modificarlos ni borrarlos) y validan cada campo. Para activarlas, copiá el archivo entero en la consola de Firebase, en **Realtime Database → Reglas → Publicar**. Pegarlo reemplaza todas las reglas, por eso incluye también las de El Escondite.

La URL de la base está en la constante `RTDB` de `index.html`.

## Archivos

- `index.html`: el juego completo.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo que permite instalarlo en el celular y usarlo sin internet.
- `database.rules.json`: reglas de la base de récords (Firebase).

## Cómo abrirlo

Para instalarlo en el celular, tiene que estar publicado en una dirección https, por ejemplo con GitHub Pages. Desde esa dirección, el navegador ofrece "Agregar a pantalla de inicio" o "Instalar app".

También podés abrir `index.html` directo en el navegador; en ese caso no se instala como app, pero los récords se comparten igual.
