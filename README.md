# Una sola línea

Acertijo para el navegador: pasa por todos los círculos con una sola línea, sin diagonales, sin cruces y sin saltos. Incluye 25 niveles, 3 retos extra y un generador que crea niveles nuevos con **una única solución**.

**▶ [Jugar ahora](https://vdeleong-tech.github.io/Una-sola-linea/)**

<p align="center">
  <img src="capturas/juego.png" width="420" alt="Nivel difícil a medio resolver, con la línea naranja pasando por 7 de 23 círculos">
</p>

## Reglas

1. Empieza en el círculo marcado con el **1**.
2. Pasa por **todos** los círculos, una sola vez por cada uno.
3. Muévete solo al círculo de al lado, arriba o abajo. No se vale en diagonal.
4. No cruces la línea ni saltes espacios vacíos.

Si te confundes, el juego te lo dice:

<p align="center">
  <img src="capturas/mula.png" width="420" alt="La palabra ¡MULA! en grande sobre el tablero después de un movimiento inválido">
</p>

**¡MULA!** sale al intentar un movimiento inválido y al quedarse sin salida. No sale apenas tomas un camino equivocado, porque eso delataría la respuesta.

## Cómo se juega

| Acción | Cómo |
|---|---|
| Avanzar | Clic en el círculo vecino, arrastrar el mouse o el dedo, o las flechas del teclado |
| Regresar | Clic en un círculo por el que ya pasaste |
| Deshacer un paso | Botón **Deshacer** o tecla Retroceso |
| Empezar de nuevo | Botón **Reiniciar** |
| Cambiar de nivel | Botones **‹** y **›**, o la lista de niveles |

Al completar un nivel aparece el botón para seguir con el próximo:

<p align="center">
  <img src="capturas/resuelto.png" width="420" alt="Nivel medio resuelto, con los 16 círculos numerados en orden">
</p>

## Niveles

| Grupo | Niveles | Círculos |
|---|---|---|
| Fácil | 1 al 6 | 8 a 13 |
| Medio | 7 al 12 | 14 a 19 |
| Difícil | 13 al 19 | 20 a 26 |
| Experto | 20 al 25 | 27 a 35 |
| Retos extra | A, B y C | 16, 21 y 29 |

Todos están abiertos desde el principio. El avance se guarda en el navegador de cada persona.

<p align="center">
  <img src="capturas/niveles.png" width="420" alt="Lista de niveles por grupo y cuadro para abrir un nivel con su código">
</p>

## Generador de niveles

Los botones **Fácil**, **Medio**, **Difícil** y **Experto** crean un nivel nuevo con cada clic.

Cada nivel generado tiene un código, como `D-048213`. Quien escriba el mismo código recibe el mismo nivel, así que sirve para retar a alguien. La letra indica la dificultad:

| Letra | Dificultad | Círculos |
|---|---|---|
| `F` | Fácil | 10 a 13 |
| `M` | Medio | 15 a 19 |
| `D` | Difícil | 20 a 24 |
| `E` | Experto | 27 a 32 |

### Cómo asegura una sola solución

El tablero se trata como un grafo: cada círculo es un nodo y se conecta con sus vecinos. Resolver el nivel es encontrar un [camino hamiltoniano](https://es.wikipedia.org/wiki/Camino_hamiltoniano) que empiece en el 1.

1. **Construcción.** Se traza un recorrido al azar que nunca repite círculo. Así existe al menos una solución.
2. **Verificación.** Una búsqueda con retroceso cuenta los caminos posibles y se detiene si encuentra un segundo. Para ir más rápido, descarta las ramas con círculos aislados o con más de un círculo obligado a ser el final.
3. **Selección.** Solo se aceptan tableros con exactamente un camino. Entre varios, se elige el que más pasos exige a quien prueba todo sin pensar.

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

## Archivos

```
index.html   El juego completo: HTML, CSS y JavaScript, sin dependencias
capturas/    Imágenes de este README
.nojekyll    Le indica a GitHub Pages que sirva los archivos tal cual
```
