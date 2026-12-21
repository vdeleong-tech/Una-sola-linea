# Una sola línea

Acertijo para el navegador: pasa por todos los círculos con una sola línea, sin diagonales, sin cruces y sin saltos. Incluye 25 niveles, 3 retos extra y un generador que crea niveles nuevos con **una única solución**. Disponible en español, inglés y portugués.

**▶ [Jugar ahora](https://vdeleong-tech.github.io/Una-sola-linea/)**

<p align="center">
  <img src="capturas/juego.png" width="720" alt="Nivel difícil a medio resolver, con la línea naranja pasando por 7 de 23 círculos">
</p>

## Reglas

1. Empieza en el círculo marcado con el **1**.
2. Pasa por **todos** los círculos, una sola vez por cada uno.
3. Muévete solo al círculo de al lado, arriba o abajo. No se vale en diagonal.
4. No cruces la línea ni saltes espacios vacíos.
5. Solo puedes retroceder **dos círculos**. Si ya no hay forma de terminar desde ahí, el juego te pide **Reiniciar**.

Si te confundes, el juego te lo dice:

<p align="center">
  <img src="capturas/mula.png" width="420" alt="Una mula enojada y la palabra ¡MULA! en grande sobre el tablero después de un movimiento inválido">
</p>

**¡MULA!** sale al intentar un movimiento inválido, al quedarse sin salida y cuando el camino ya no tiene solución con los dos pasos que puedes retroceder. No sale apenas tomas un camino equivocado, porque eso delataría la respuesta.

## Cómo se juega

| Acción | Cómo |
|---|---|
| Avanzar | Clic en el círculo vecino, arrastrar el mouse o el dedo, o las flechas del teclado |
| Regresar (máximo dos círculos) | Clic en un círculo por el que ya pasaste, botón **Deshacer** o tecla Retroceso |
| Empezar de nuevo | Botón **Reiniciar** |
| Cambiar de nivel | Botones **‹** y **›**, o la lista de niveles |
| Cambiar idioma o dificultad | Botón **Menú** |

Al completar un nivel, el juego pasa solo al siguiente. Después del último de cada dificultad genera uno nuevo:

<p align="center">
  <img src="capturas/resuelto.png" width="420" alt="Nivel medio resuelto, con los 16 círculos numerados en orden">
</p>

## Menú

El botón **Menú** cambia el idioma y la dificultad. El juego empieza en el idioma del navegador si es español, inglés o portugués, y recuerda lo que elijas.

<p align="center">
  <img src="capturas/menu.png" width="720" alt="Menú abierto con los idiomas español, inglés y portugués y las cuatro dificultades">
</p>

## Niveles

| Grupo | Niveles | Círculos |
|---|---|---|
| Fácil | 1 al 6 | 13 a 18 |
| Medio | 7 al 12 y reto extra A | 19 a 27 |
| Difícil | 13 al 19 y reto extra B | 25 a 33 |
| Experto | 20 al 25 y reto extra C | 34 a 46 |

Todos están abiertos desde el principio. El avance se guarda en el navegador de cada persona.

## Generador de niveles

El botón **Generar un nivel nuevo** crea un nivel distinto con cada clic, en la dificultad que tengas elegida.

Cada nivel generado tiene un código, como `D-048213`. Quien escriba el mismo código recibe el mismo nivel, así que sirve para retar a alguien. La letra indica la dificultad:

| Letra | Dificultad | Círculos |
|---|---|---|
| `F` | Fácil | 15 a 18 |
| `M` | Medio | 21 a 25 |
| `D` | Difícil | 27 a 31 |
| `E` | Experto | 36 a 40 |

### Cómo asegura una sola solución

El tablero se trata como un grafo: cada círculo es un nodo y se conecta con sus vecinos. Resolver el nivel es encontrar un [camino hamiltoniano](https://es.wikipedia.org/wiki/Camino_hamiltoniano) que empiece en el 1.

1. **Construcción.** Se traza un recorrido al azar que nunca repite círculo. Así existe al menos una solución.
2. **Verificación.** Una búsqueda con retroceso cuenta los caminos posibles y se detiene si encuentra un segundo. Para ir más rápido, descarta las ramas con círculos aislados o con más de un círculo obligado a ser el final.
3. **Selección.** Solo se aceptan tableros con exactamente un camino. Entre varios candidatos se elige el más difícil: el que deja más decisiones abiertas después de aplicar la lógica básica (no aislar círculos y no dejar más de un final posible). Así gana el nivel que obliga a pensar, no solo el más grande.

El azar sale de un generador con semilla (mulberry32). La semilla es el número del código, y por eso el mismo código produce siempre el mismo nivel.

## En el celular

Funciona en computadora, tableta y teléfono, con tema claro y oscuro según el dispositivo.

<p align="center">
  <img src="capturas/celular.png" width="260" alt="El juego en un teléfono con tema oscuro">
</p>

## Usarlo en tu computadora

No hay nada que instalar. Descarga el repositorio (**Code → Download ZIP**) y abre `index.html` en el navegador. Funciona sin internet; solo cambia el tipo de letra.

## Publicarlo con GitHub Pages

1. En el repositorio, entra a **Settings → Pages**.
2. En **Source**, elige **Deploy from a branch**.
3. En **Branch**, elige **main** y **/ (root)**, y presiona **Save**.
4. Espera unos minutos y abre <https://vdeleong-tech.github.io/Una-sola-linea/>.

## Autoría y versiones

Creado por [vdeleong-tech](https://github.com/vdeleong-tech). El pie de página del juego muestra el autor, la versión, la fecha y un enlace al [historial de cambios](https://github.com/vdeleong-tech/Una-sola-linea/commits/main).

| Versión | Fecha | Cambios |
|---|---|---|
| 2.2.0 | 21 de diciembre de 2026 | Solo se puede retroceder dos círculos, aviso cuando ya no hay solución y cambio automático de nivel |
| 2.1.0 | 21 de diciembre de 2026 | Niveles más difíciles: tableros más grandes y una medida de dificultad más exigente. El avance guardado se reinicia |
| 2.0.0 | 18 de diciembre de 2026 | Menú de idioma y dificultad, tres idiomas, pie de página y diseño nuevo |
| 1.0.0 | 18 de diciembre de 2026 | Primera versión: 25 niveles, retos extra y generador |

## Archivos

```
index.html   El juego completo: HTML, CSS y JavaScript, sin dependencias
capturas/    Imágenes de este README
```
