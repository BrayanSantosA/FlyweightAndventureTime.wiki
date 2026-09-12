# Wiki — El Ejército de Gunters del Rey Helado

## 1. El problema

El Rey Helado quiere un ejército de 100 000 Gunters, pero solo existen 2
variantes reales: **Normal** y **Con sombrero de mago**. Si cada Gunter se
crea como un objeto completo (tipo + sonido + posición), se terminan creando
100 000 objetos casi idénticos, la mayoría repitiendo el mismo tipo y el
mismo sonido una y otra vez. Eso es lo que agota los recursos de la máquina
del Rey Helado.

## 2. Estado intrínseco vs. extrínseco

| Dato | ¿Cambia entre Gunters? | Clasificación |
|---|---|---|
| `tipo` ("Normal" / "Con sombrero") | No — solo hay 2 valores posibles | **Intrínseco** |
| `sonido` ("Wenk") | No — es el mismo para todos | **Intrínseco** |
| `x, y` (posición en el iceberg) | Sí — cada Gunter tiene la suya | **Extrínseco** |

El patrón Flyweight separa estos dos tipos de estado: lo intrínseco se
comparte en un solo objeto por variante, y lo extrínseco se pasa como
parámetro en el momento en que se necesita, en vez de guardarse repetido en
cada instancia.

## 3. Las cuatro piezas del patrón (paquete `conflyweight`)

- **`Gunter` (Flyweight):** guarda `tipo` y `sonido` (estado intrínseco).
  `hacerSonido(x, y)` recibe la posición como parámetro en vez de
  almacenarla.
- **`PosicionGunter` (Contexto):** guarda `x`, `y` (estado extrínseco) y una
  referencia al `Gunter` que le corresponde. `activar()` delega en
  `gunter.hacerSonido(x, y)`.
- **`FabricaGunter` (Fábrica):** mantiene un `HashMap<String, Gunter>` como
  pool. `obtenerGunter(tipo)` devuelve el `Gunter` ya creado para ese tipo,
  o crea uno nuevo solo la primera vez que aparece ese tipo.
- **`Main` (Cliente):** crea 100 000 `PosicionGunter`, alternando tipo y con
  posición aleatoria, pidiéndole el `Gunter` correspondiente a la fábrica
  cada vez. Al final imprime cuántos objetos `Gunter` se crearon realmente.

Como solo hay 2 tipos posibles, la fábrica nunca crea más de 2 objetos
`Gunter`, sin importar si el ejército tiene 500 o 100 000 integrantes:

```
Total de pingüinos simulados: 100000
Total de objetos Flyweight (Gunter) creados: 2
```

## 4. La versión sin el patrón (paquete `sinflyweight`)

`GunterCompleto` guarda en cada instancia tanto el estado intrínseco
(`tipo`, `sonido`) como el extrínseco (`x`, `y`), sin fábrica ni
reutilización. Se crean 100 000 instancias reales de `GunterCompleto`, una
por cada pingüino simulado — el mismo `tipo` y el mismo `sonido` quedan
duplicados en cada una de ellas.

## 5. Medición de memoria

Ambas versiones se ejecutaron bajo las mismas condiciones (100 000 Gunters,
misma semilla de aleatoriedad para las posiciones, misma JVM), midiendo la
memoria con `MemoryDisplay.memoriaUsadaMB()` antes y después de construir el
ejército.

| | Con Flyweight | Sin Flyweight |
|---|---|---|
| Objetos de gran tamaño creados | 2 | 100 000 |
| Memoria antes (MB) | 1 | 1 |
| Memoria después (MB) | 1 | 4 |
| **Memoria consumida (MB)** | **0** | **3** |

## Salida en consola sin Flyweight

<img width="716" height="392" alt="image" src="https://github.com/user-attachments/assets/b6e36377-0b40-430b-8154-a730ddeb66a9" />

## Salida en consola con Flyweight

<img width="719" height="509" alt="image" src="https://github.com/user-attachments/assets/db401d8e-989d-4e4b-ab3f-6a695e71ae9b" />

*(Valores obtenidos ejecutando `conflyweight.Main` y `sinflyweight.Main` con
OpenJDK 21; pueden variar levemente entre ejecuciones o máquinas, pero la
diferencia entre ambas versiones se mantiene consistente.)*

Aunque la reducción en MB no parece enorme a esta escala (la JVM ya reserva
memoria de más para el heap), lo relevante es la métrica del enunciado:
**con Flyweight se crean 2 objetos "pesados" en vez de 100 000**, y esa
diferencia crece linealmente con el tamaño del ejército — con 1 millón de
Gunters, la versión sin Flyweight seguiría creando 1 millón de objetos
completos, mientras que la versión con Flyweight seguiría creando solo 2.

## 6. Diagrama de clases
<img width="1333" height="648" alt="image" src="https://github.com/user-attachments/assets/2332ef2f-67f7-44dd-af71-b72b21007e0e" />

```