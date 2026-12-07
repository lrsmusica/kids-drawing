# Taller de Dibujo

App para que una niña de 7 años aprenda a dibujar paso a paso, en tres unidades:

1. **Dibujar por partes**: gato, casa y pez, armados con círculos, óvalos y triángulos.
2. **Luz y sombra**: un laboratorio donde se arrastra el sol y se ven el brillo, la sombra propia y la sombra en el piso; luego una pelota y un cubo sombreados por zonas (claro, medio y oscuro).
3. **Perspectiva**: un laboratorio donde se mueve el punto de fuga; luego un camino con árboles y una caja en perspectiva de un punto.
4. **Construir con bloques**: se elige una forma (cuadrado, rectángulo, triángulo, semicírculo, círculo, arco, trapecio, estrella, óvalo, rombo, hexágono, corazón, nube), se pinta con el dedo o con diseños (ladrillos, tejas, madera, ventanas...) y se guarda en la caja. Después se construye una casa, un edificio, un carro, un castillo, un tren, un barco, un cohete, un robot, un árbol o un jardín: las piezas encajan solas sobre siluetas punteadas. También hay construcción libre con luz y sombra.

Cada lección tiene un modo **Calcar** (línea punteada para seguir) y un modo **Copiar** (dibujar mirando el modelo). También incluye la herramienta **Sombra**, que se oscurece con cada pasada como un lápiz de grafito, una voz que lee los pasos, una galería y dibujo libre.

## Tigrecito

Un cachorro de felino naranja con manchas, sentado sobre un bloque rosado, es el profe: aparece en la esquina, le habla a Chiara por su nombre, le explica cada paso, la felicita y le da trucos. Si se activa "Tigrecito habla en voz alta", lo dice con la voz del dispositivo. Al tocarlo repite la instrucción o da una idea.

## Cómo usarla

Abre `index.html` en el navegador de una tablet o un computador. No necesita servidor ni internet, salvo para cargar las fuentes. Los dibujos y las estrellas se guardan solo en ese navegador.

---

# Taller de Costura (`costura/`)

App para que Malí aprenda a coser a mano, con la misma interfaz de vidrio que el Taller de Dibujo y una estética de ilustración de moda (colores pastel con contorno de tinta). La guía es **Malí, la costurera**, un dibujo de ella misma con una cinta métrica al cuello.

1. **Antes de coser**: los materiales (aguja de punta roma, hilo de bordar, fieltro, tijeras, alfiletero, dedal, bastidor, botones, relleno y tiza), enhebrar la aguja (con un minijuego) y hacer el nudo.
2. **Las puntadas**: se practican con el dedo tocando los puntos en orden, "sube" y "baja": puntada recta, pespunte, festón, punto de cruz y pegar un botón. Se puede ver el revés de la tela y pedir una demostración.
3. **Proyectos de verdad**: marcalibros, pegar un botón, corazón relleno, monedero y bordar la inicial, paso a paso. Al terminar se sube una foto a la galería.
4. **Taller de moda**: viste un maniquí con prendas y elige color y tela; se guarda el diseño en la galería.

Se abre en `costura/index.html` (en Netlify: `/costura/`).

---

# Atelier de Malí (`moda3d/`)

Juego en 3D (three.js) para aprender a coser, con la misma estética de vidrio y colores pastel. Todo el arte está hecho con figuras 3D propias.

1. **Elegir**: en el vestidor, Malí escoge una prenda (camiseta, blusa de volantes, top, sudadera, falda, falda de vuelo, pantalón, short, vestidos, tenis, botas o bailarinas), el color y el estampado, y se la prueba a su muñeca 3D. La muñeca se puede personalizar: tono de piel, color y estilo de pelo, color de ojos.
2. **Trazar**: en la mesa de corte, los moldes de papel están sobre la tela; con el dedo traza con tiza cada pieza.
3. **Cortar**: pasa la tijera por la línea de tiza y las piezas se levantan de la tela.
4. **Coser**: en la máquina de coser, mantiene presionado el pedal y la prenda avanza bajo la aguja, costura por costura.
5. **¡Lista!**: la muñeca se pone la prenda terminada; se puede tomar una foto y guardarla en el armario.

También tiene **Puntadas 3D** (puntada recta, pespunte, punto de cruz y pegar un botón en un bastidor que se puede girar para ver el revés) y **Mi armario** con la ropa hecha y las fotos.

La muñeca del Atelier es **Malí**, diseñada en VRoid Studio (`moda3d/mali.vrm`, formato VRM 1.0, cargado con @pixiv/three-vrm). La ropa se construye sobre un cuerpo base y luego se ajusta automáticamente a las medidas del cuerpo de la muñeca (torso, piernas y brazos), así que se puede cambiar el archivo `mali.vrm` por otra muñeca de VRoid y la ropa se adapta sola.

**Créditos de peinados:** modelos de [zHairezt](https://sketchfab.com/zHairezt) en Sketchfab, licencia CC BY 4.0 (Two Braids With Bangs, Two long ponytails, High Short Ponytail, Long Hair With Bow, Long Hair With Buns, High Bun With Bangs, Low Bun With Bangs, Long Wavy Brown Hair, Long hair cut in layers, Short Wavy Hair With Bangs, Very Long Hair). Se recolorean y ajustan a la cabeza de la muñeca en el juego.

**Créditos de accesorios (Sketchfab, CC BY 4.0):** Bucket Hat (lovef1st_), Flower Sun Hat (Sleepingcattoo), Hair Bow (Rauschkugel), Low Poly Royal Sapphire Tiara (Axinovium), Stylized Aviator Sunglasses (dymrkv), Stars Earrings (Francesca Cepparulo), Candy Bow Earring (Reitanna Seishin), Pearl Necklace (C.U.V), Bead Bracelet (SpaceCat).
