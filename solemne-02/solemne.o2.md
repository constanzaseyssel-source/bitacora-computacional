# solemne-02

https://editor.p5js.org/frrrida/sketches/ALjVb20af

## Integrantes del grupo

- frida Gonzales https://github.com/frrrida
- Constanza Seyssel https://github.com/constanzaseyssel-source

## Descripción del disco

![Portada de álbum No somos iguales!!](./img/face.jpg)

- No somos iguales
- 2025
- FaceBrooklyn
- Tracklist:

```txt
disco 1
   1. el combito 
   2. #millones 
   3. incompatibles by FaceBrooklyn & paopao 
   4. sssubelo by FaceBrooklyn & Taiko 
   5. meteoro by FaceBrooklyn & Young Cister 
   6. sexxx break 

disco 2
    7. algo parecidos by FaceBrooklyn & Nina (VEN) 
    8. cruela 
    9. down bby by FaceBrooklyn & Juanki 
    10. amarte fuerte 
    11. no voy a estar mañana by FaceBrooklyn & Nsqk 
    12. aprovechame hoy
```

- Aspecto del álbum a desarrollar (premisa)

> Nosotras quisimos basarnos en la idea principal del álbum “No somos iguales” de FaceBrooklyn a través de animación, contraste y transformación constante. Nuestro código construye una dinámica donde la imagen, el color y las formas cambian constantemente, ya que el álbum habla de diferencias, identidades y tensiones entre opuestos, tratando asi de mostrar que nada es estable, todo va cambiando.Visualmente, el código funciona como un “beat visual” que nunca se detiene.

## Conclusión del proceso

- Distancia entre premisa y resultado

> Creemos que si se logra transmitir este efecto de movimiento constante y que está inspirado en la estética del álbum.
>

- Cosas no conseguidas

> Nos hubiera gustado poder utilizar una tipografia que se pareciera mas a la del álbum para garegar texto a la portada
> Tambien queriamos hacer que la idea de la dualidad se representara al hacer click y que se vieran dos cosas diferentes 

- Descubrimientos al trabajar

> Logramos entender como funcionaba el % y lo mucho que sirve para generar ciclos tanto en figuras como en la imagen
> tambien aprendimos como hacer que la imagen avance en loop hacia abajo sin desaparecer del lienzo creando dos imagenes

## Explicación del código (3 aspectos)

### Bloque de código 1

```js
estrella(0, 0, 6, tam, tam * 0.3);
function estrella(x, y, puntas, r1, r2) {
 beginShape();
 for (let i = 0; i < puntas * 2; i++) {
let ang = TWO_PI * i / (puntas * 2);
 if (i % 2 == 0) {
    r = r1;
else {
   r = r2;
 let px = x + cos(ang) * r;
    let py = y + sin(ang) * r;
    vertex(px, py);
  }

  endShape(CLOSE);

```
Este bloque dibuja la estrella principal de 6 puntas en el centro del lienzo con los angulos especificos.

### Bloque de código 2

```js
let fondo;
let y = 0;
 fondo = loadImage("face.jpg");

y = (y + 4) % height;

image(fondo, 0, y, width, height);
image(fondo, 0, y - height, width, height);
}
```

Con esto logramos colocar la imagen con el efecto de movimiento en loop de arriba hacia abajo
### Bloque de código 3

```js

let tam;

  push();

  translate(width / 2, height / 2);
  rotate(radians(frameCount * -2));
  noStroke();

  if (fase < 30) {
    fill(255);
  } 
  else {
    fill(0);
  }
let tam = map(mouseX, 0, width, 50, 250);
}
```

Con esta función logramos hacer que la estrella pueda moverse con la posición del mouse x sin deformarse
### Declaración sobre el uso de IA

- IA utilizada(s) y tipo de licencia (pago, gratuita)

> ChatGPT - Versión gratuita

- Problema a resolver a través de la IA

> Lograr el movimiento de la imagen sin que se desaparezca del lienzo

- Prompts utilizados

> *pegar mi código de p5* basado en ese codigo de p5.js como podriamos hacer que la imagen que colocamos pueda moverse de arriba hacia abajo en loop sin desaparecer del lienzo
> *pegar mi código de p5* como podemos hacer que nuestra estrella que está al centro del lienzo pueda rotar dentro del mismo eje 

- Secciones de código entregadas por la IA

```js
let y2 = 0;

function draw() {
  y2 = (y2 + 3) % (height + 200);

  image(fondo, 200, y2 - 200, 100, 100);
}

```js
push();

  translate(width / 2, height / 2);
  rotate(radians(frameCount * -2));
  noStroke();

  if (fase < 30) {
    fill(255);
  } 
  else {
    fill(0);
  }
let tam = map(mouseX, 0, width, 50, 250);

estrella(0, 0, 6, tam, tam * 0.3);

  pop();
## Bibliografía

https://chatgpt.com/
