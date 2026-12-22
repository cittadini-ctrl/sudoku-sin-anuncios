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

En claude.ai, los récords se guardan en la base de datos del artefacto y los ve quien abra el juego con el link. Si el archivo se abre fuera de claude.ai, por ejemplo directo en el navegador, quedan guardados solo en ese dispositivo.

## Cómo abrirlo

Abrí `index.html` en el navegador. No necesita instalar nada.
