# 🏆 Último en pie — Battle Royale 2D

Juego battle royale 2D visto desde arriba para móvil y navegador, original, sin marcas ni materiales de otros juegos. Está pensado para jugar en **horizontal**, con más campo de visión lateral; si el móvil está en vertical, el juego te pide girarlo.

Empezáis **30 combatientes** en un avión que cruza entera una isla mucho más grande, con **10 pueblos con nombre** —Valverde, Puerto Sol, Monte Alto, Río Claro, La Vega, San Roque, Brisa Mar, Olivar, Peña Alta y Cruce del Sur—, hierba, árboles, rocas, casas y caminos, para que no os encontréis enseguida. Mira el mapa abajo a la derecha, con los nombres de los pueblos, y toca **SALTAR** donde quieras caer; en los pueblos hay mejor botín. Al aterrizar, el juego coloca a cada combatiente en el suelo libre más cercano con salida, así nadie queda encima de un árbol o una roca ni atrapado en un recoveco entre casas; si alguien se atasca contra un obstáculo, se desliza por el borde o se le recoloca al punto libre más cercano. Empiezas con pistola y puedes llevar **dos armas**. Los otros 29 los controla la máquina: caen repartidos por la ruta del avión, se mueven, recogen, se enfrentan entre ellos y contigo. La **zona segura se cierra en 7 fases** acordes al tamaño de la isla y fuera de ella pierdes vida, así que al final los encuentros son inevitables. Gana el último en pie.

## Botín por rarezas

Todo el botín bueno tiene rareza, con su color en el suelo y en pantalla:

- ⚪ **Común** (blanco), 🟢 **Poco común** (verde), 🔵 **Raro** (azul), 🟣 **Épico** (morado) y 🟡 **Legendario** (dorado).
- **Armas**: a mayor rareza, más daño, más precisión y más alcance. Un rifle legendario pega un 38 % más que uno común. Cada una de tus dos armas guarda su rareza al cambiar.
- **Chaleco y casco por niveles 1, 2 y 3**: el chaleco reduce el daño un 18 %, 28 % o 40 % y el casco un 12 %, 20 % o 30 % (entre los dos, máximo un 60 %). Solo se recoge si es mejor que el que llevas.
- **Accesorios** que se equipan al recogerlos: 🔭 **mira** (más precisión y alcance), 📦 **cargador grande** (cargador un 50 % mayor) y 🔇 **silenciador** (disparas más flojo y los rivales tardan más en oírte).
- Si pasas junto a una mejora, el juego te avisa: «⬆️ Mejora cerca». En pantalla ves la rareza de tu arma, el nivel de chaleco y casco y tus accesorios.

## Cómo se juega

- **Pantalla horizontal**: al instalarla como app se abre en horizontal; en el navegador, gira el móvil cuando te lo pida. La cámara muestra más isla a izquierda y derecha.
- **Joystick izquierdo MOVER 🕹️**: moverte por la isla, con la cámara siguiéndote. La dirección en la que lo empujes es también la de apuntado: una flecha dorada marca hacia dónde mira tu personaje, y al soltarlo se mantiene la última dirección. Es grande, semitransparente y cómodo para el pulgar.
- **Joystick derecho DISPARAR 🔫**: el gatillo. Disparas en la dirección a la que apunta el joystick izquierdo, lo arrastres hacia donde lo arrastres; su dirección no cambia el disparo. Tiene zona muerta para no disparar sin querer. Las armas automáticas (subfusil y rifle) disparan mientras lo mantengas; las de tiro a tiro (pistola, escopeta y francotirador) disparan una vez por arrastre: suelta y vuelve a arrastrarlo para el siguiente tiro. Puedes moverte y disparar a la vez, y tocar los botones con otro dedo sin soltar los joysticks.
- **CURAR ✚**: botón redondo grande en la fila de botones sobre el joystick de disparar; usa un botiquín y recuperas vida. Si no puedes curarte, el juego te dice por qué.
- **RECARGA ↻**: recarga el cargador con tus balas de reserva; cada arma tarda lo suyo. Al quedarte sin balas en el cargador, recarga sola.
- **CAMBIAR ⇄**: alterna entre tus dos armas. La segunda arma se guarda sola al pasar por encima de ella.
- **COGER 🔫**: botón que aparece junto a un arma cuando ya llevas dos o ya tienes esa, para cambiarla por la que llevas en la mano. Munición, botiquines, chaleco, casco y accesorios se recogen al pasar por encima.
- En pantalla: vivos, tus eliminaciones, vida, nivel de chaleco y casco, accesorios, tus dos armas con su rareza, balas del cargador y de reserva, y botiquines.
- **Mapa abajo a la derecha**: grande durante el vuelo, con la ruta del avión y los pueblos con nombre, y como minimapa durante la partida con la zona segura, los pueblos y tu posición. El botón **SALTAR 🪂** queda a la izquierda para no taparlo.
- Sonido con interruptor y vibración al disparar y recibir daño.
- Al terminar verás tu puesto o la victoria «¡Último en pie!», con récord guardado en el dispositivo: mejor puesto, victorias y más eliminaciones.
- En ordenador también funciona con WASD o flechas, espacio para disparar, H para curarte, R para recargar y Q para cambiar de arma.

## Armas

Cada arma dispara como dispara esa arma, con su sonido, su fogonazo y su retroceso:

- **Pistola**: tiro a tiro, sonido seco, cargador de 12. Con la que empiezas.
- **Escopeta**: tiro a tiro, 7 perdigones en abanico, sonido grave y retroceso fuerte; devastadora de cerca y floja de lejos. Cargador de 5.
- **Subfusil**: automática rapidísima y dispersa, ideal de cerca; de lejos pierde fuerza. Cargador de 32.
- **Rifle**: automático, rápido, preciso y de buen alcance. Cargador de 30.
- **Francotirador**: tiro a tiro, bala rapidísima, daño enorme, sonido fuerte con eco y línea de mira roja al apuntar; lento entre tiro y tiro. Cargador de 5.

## Tecnología

Un solo archivo `index.html` con canvas, sin librerías externas. App instalable desde la web (PWA) con `manifest.json`, `sw.js` e iconos, y funciona sin conexión una vez instalada. Los rivales son controlados por la máquina; no hay juego en línea.

## Autor

Jose Antonio Morales Tomás. Todos los derechos reservados.
