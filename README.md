# Senda de la Horda

Juego sencillo de hordas en un solo archivo HTML: una guardiana avanza por un camino del bosque, su ballesta dispara sola contra los monstruos que bajan, y en el camino aparecen puertas que mejoran (azules) o empeoran (rojas) sus disparos.

## Cómo jugar

Abre `index.html` en cualquier navegador.

- Mantén pulsada la barra espaciadora (o el botón «Disparar») para disparar; un toque suelta un solo disparo. Las flechas van siempre de frente, así que hay que colocarse delante de los monstruos.
- Todo el juego se ve en 3D con Three.js, que va incluido en `lib/` (licencia MIT en `lib/THREE-LICENSE.txt`), así que se juega sin internet.
- Tiene sonido sintetizado (sin archivos): disparo suave, un sonido distinto al morir cada tipo de enemigo una fanfarria al superar el nivel y música de aventura de fondo durante cada nivel. La tecla M o el altavoz lo quitan.
- Arrastra con el ratón o el dedo, o usa ← → / A D, para moverte.
- Pasa por la puerta que más te convenga.
- Los brutos y el jefe brillan un momento y lanzan bolas de energía hacia la heroína: se esquivan moviéndose o se destruyen con flechas.
- Pausa con el botón de arriba a la izquierda, o con P o Esc. El juego también se pausa solo si cambias de pestaña o de ventana.
- Al superar cada nivel hay un reto de matemáticas con números de un dígito (suma, resta, multiplicación y división, por turnos). Hay 4 respuestas; si se elige una incorrecta se marca y se puede volver a intentar. Al acertar, la ballesta sube de rango: madera → hierro (las flechas explotan y dañan a los de al lado) → oro (brillo y 20% de golpes críticos x2) → cristal (congela y frena al enemigo; si muere congelado, se rompe en hielo).
- Derrota todos los monstruos del nivel para pasar al siguiente. Al final de cada nivel aparece un jefe.
- Cada puerta tiene dos lados que cambian la misma estadística (Ballestas o Daño) con operaciones distintas: +1, +2, +3, ×2, -1, -2 o ÷2. Un pilar en el centro obliga a elegir uno, y el lado que te deja menos se ve en rojo suave. Las puertas de Ballestas y de Daño se van alternando. Al pasar, el juego muestra la cuenta y si había una opción mejor.
- Cada nivel empieza con la ballesta básica. La vida de los monstruos crece según el poder que tendría quien eligiera siempre la mejor puerta, así que para ganar hay que elegir bien casi siempre.
