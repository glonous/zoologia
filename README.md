# Zoología · Cartas extra

Cartas de preguntas adicionales para el juego de mesa Zoología, con mazo familiar y mazo adulto.

Es un único `index.html`, sin instalación. Las preguntas están en las listas `CARTAS` de ese archivo.

- Cada carta tiene un código según su posición: F1, F2... (familiar) y A1, A2... (adulto).
- Las cartas nuevas se añaden al final de su lista, para no cambiar los códigos.
- Para quitar una carta no se borra: se pone su código en `ANULADAS`. Deja de salir, pero sigue visible en «Ver todo el mazo».
- Antes de crear cartas nuevas, hay que revisar también las anuladas para no repetirlas.

 La espera se cambia en `SEGUNDOS`.

Los jugadores (hasta 6, opcionales) y las cartas que han recibido se guardan solo en el navegador de ese móvil. «Nueva partida» vacía las cartas recibidas y conserva los nombres.

Para publicarla: Settings > Pages > Deploy from a branch > `main` / `(root)`.
