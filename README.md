# Senda de la Horda

Juego sencillo de hordas en un solo archivo HTML: una guardiana avanza por un camino del bosque, su ballesta dispara sola contra los monstruos que bajan, y en el camino aparecen mejoras flotantes que suben (azul) o bajan (rojo) sus disparos.

## Cómo jugar

Abre `index.html` en cualquier navegador.

- Mantén pulsada la barra espaciadora (o el botón «Disparar») para disparar; un toque suelta un solo disparo. Las flechas van siempre de frente, así que hay que colocarse delante de los monstruos.
- Todo el juego se ve en 3D con Three.js, que va incluido en `lib/` (licencia MIT en `lib/THREE-LICENSE.txt`), así que se juega sin internet.
- Tiene sonido sintetizado (sin archivos): disparo suave, un sonido distinto al morir cada tipo de enemigo una fanfarria al superar el nivel y música de aventura de fondo durante cada nivel. La tecla M o el altavoz lo quitan.
- Arrastra con el ratón o el dedo, o usa ← → / A D, para moverte.
- Pasa por la puerta que más te convenga.
- Los brutos y el jefe brillan un momento y lanzan bolas de energía hacia la heroína: se esquivan moviéndose o se destruyen con flechas.
- Los brutos (los enemigos medianos) a veces embisten: se paran, brillan en rojo con un «¡!», aparece un carril rojo en el suelo y corren en línea recta. Si la heroína se aparta, pasan de largo («¡Esquivado!»).
- Todos los personajes tienen estilo caricatura (sombreado plano de dibujo animado y contorno oscuro). Enemigos de siempre: trasgo (frijolito verde), corredor (zorrito), bruto (grandullón de un ojo) y jefe (rey rojo con corona, cuernos y báculo). Cada uno sale con pequeñas diferencias de tamaño, tono y adornos. La heroína es una arquera de cabeza grande con coleta, capa y carcaj.
- Enemigos nuevos, uno cada dos niveles:
  - Nivel 2, hongo saltarín: avanza a saltos y cambia de carril en cada salto.
  - Nivel 4, topo hondero: lanza piedritas con su honda (se esquivan o se destruyen con flechas).
  - Nivel 6, murciélago: vuela en zigzag.
  - Nivel 8, gelatina: al morir se divide en dos gelatinas pequeñas (estas no cuentan para el objetivo del nivel).
- El jefe alterna ese abanico con una roca que lanza en parábola hacia donde está la heroína. Un círculo rojo en el suelo marca dónde caerá; las flechas no la paran, así que solo se esquiva moviéndose.
- Pausa con el botón de arriba a la izquierda, o con P o Esc. El juego también se pausa solo si cambias de pestaña o de ventana.
- Al ganar un nivel la heroína se gira hacia el jugador, la cámara se acerca y celebra con un gesto que cambia en cada nivel (saludo, salto, giro y baile). Al completar el nivel 10 hay una fiesta más larga con fuegos artificiales. La celebración se salta con un toque o una tecla, y después sale el reto de matemáticas.
- La pantalla de inicio solo tiene «Jugar» y «? Ayuda». La explicación de cómo se juega está en la ayuda, que también se abre desde la pausa.
- Cada nivel termina con un jefe distinto: Rey Trasgo, Gran Hongo, Gólem de Piedra, Reina Topo, Rey Calabaza, Conde Murciélago, Dragoncito, Reina Gelatina, Mago Búho y Rey de la Horda. Al llegar se anuncia su nombre.
- Los enemigos siempre caminan hacia delante sobre el camino (nunca retroceden).
- Hay 10 niveles. Al superar cada nivel hay un reto de matemáticas con números de un dígito (suma, resta, multiplicación y división, por turnos). Hay 4 respuestas; si se elige una incorrecta se marca y se puede volver a intentar. Al acertar se pasa al siguiente nivel. Al superar el nivel 10 se completa la aventura y se puede jugar de nuevo.
- En cada nivel la heroína estrena ballesta y empieza con 1 más de daño (nivel 1 = daño 1, nivel 10 = daño 10). Hay 5 materiales y cada uno tiene un segundo rango más fuerte:
  1. Madera · 2. Madera barnizada: sin efecto especial.
  3. Hierro · 4. Hierro templado: las flechas explotan y dañan a los de al lado (el templado, con más alcance y más daño).
  5. Plata · 6. Plata pulida: las flechas atraviesan a 1 enemigo (la pulida, a 2).
  7. Oro · 8. Oro labrado: brillo y golpes críticos x2 (20 %, y 30 % el labrado).
  9. Diamante · 10. Diamante tallado: congela y frena al enemigo; si muere congelado se rompe en hielo. El tallado congela más tiempo y su hielo daña a los de al lado.
- Derrota todos los monstruos del nivel para pasar al siguiente. Al final de cada nivel aparece un jefe.
- Cada puerta tiene dos lados que cambian la misma estadística (Ballestas o Daño) con operaciones distintas: +1, +2, +3, ×2, -1, -2 o ÷2. Las mejoras flotan en el aire, sin marco ni columna: solo cuenta el lado por el que pasa la heroína, y el que te deja menos se ve en rojo suave. Las puertas de Ballestas y de Daño se van alternando. Al pasar, el juego muestra la cuenta y si había una opción mejor.
- Cada nivel empieza con 1 ballesta y el daño de su arma. La vida de los monstruos crece según el poder que tendría quien eligiera siempre la mejor puerta, así que para ganar hay que elegir bien casi siempre.
