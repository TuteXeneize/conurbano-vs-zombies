# Conurbano vs. Zombies

Juego estilo *tower defense* hecho en **Wollok Game** (`4.2.3`) como trabajo práctico grupal de **Paradigmas de Programación** (UTN FRBA, 2026).

> **Copia de portfolio:** este repositorio es una copia limpia del proyecto grupal del equipo **FuncionaDeCasualidad** conservada para portfolio.
>
> **Integrantes:** Pablo Manevy, Matías Orlando, Camila Echavarria, Mateo Thibes y Luciano Aieta.
>
> **Mi aporte (Matías Orlando):** implementación de `Mapa` y `Casillero` en `mapa.wlk` (grilla, colecciones separadas de entidades, `entidades()`, copias defensivas y consultas espaciales), selección de defensas por teclado (`1` / `2` / `3`) en `controles.wlk`, sus tests unitarios (`tests/testMapa.wtest`, `tests/testControles.wtest`) y documentación.

## Cómo ejecutarlo

Con [Wollok CLI](https://www.wollok.org/) instalado, desde la raíz del proyecto:

```bash
wollok run juego.ConurbanoVsZombies -p ./
```

Después abrí `http://localhost:3000` en tu navegador.

## Objetivo

Defendé tu casa (columna izquierda) evitando que los zombies crucen el tablero de 5 filas × 9 columnas.

- **Ganás** si sobrevivís a las **3 oleadas** definidas en `oleadas.wlk` y eliminás a todos los zombies de la oleada final.
- **Perdés** si algún zombie llega a la casa.

La barra superior muestra tus pesos, la velocidad (`1x` o `2x`), el estado de la partida y la defensa seleccionada (con indicador de lista o en recarga). Para reiniciar una vez terminada la partida, volvé a ejecutar el programa.

## Controles

- **`1` / `2` / `3`**: seleccionar **Vendecursos**, **Verdulero** o **Panadero**.
- **Clic en el panel superior**: seleccionar la defensa haciendo clic en su retrato.
- **Flechas (`↑` `↓` `←` `→`)**: mover el cursor por el tablero (muestra vista previa si la casilla es válida).
- **`Enter`**: colocar la defensa seleccionada en la casilla del cursor.
- **`R`**: alternar entre velocidad normal (`1x`) y doble (`2x`).

Para colocar una defensa necesitás tener saldo suficiente, que no esté en recarga, que el casillero esté libre y que no sea la última columna (reservada para la aparición de zombies).

## Defensas y economía

Arrancás con **200 pesos** y recibís **25 pesos** automáticos por segundo.

| Defensa | Costo | Vida | Recarga | Qué hace |
| :--- | :---: | :---: | :---: | :--- |
| **Vendecursos** | 50 | 100 | 0,5 s | Genera 25 pesos por segundo. |
| **Verdulero** | 100 | 50 | 0,5 s | Lanza tomates (20 de daño) al zombie más cercano de su fila. |
| **Panadero** | 50 | 500 | 2 s | Barrera defensiva: recibe un 30% menos de daño. |

## Zombies

| Zombie | Vida | Particularidad |
| :--- | :---: | :--- |
| **Común** | 100 | Avanza de derecha a izquierda y muerde a la defensa que tenga delante. |
| **Albañil** | 300 | Más resistente y más lento que el común. |
| **Motoquero** | 100 | En moto es más rápido e inmune al daño (*State* `enMoto`/`aPie`); al chocar una defensa se baja y pelea como un común. |
| **Inspector** | 100 | Mientras siga vivo, bloquea la producción de todos los Vendecursos. |

## Arquitectura y diseño

El detalle de clases y decisiones de diseño (polimorfismo, *Null Object* con `ningunaDefensa` y `sinMasOleadas`, *State* en `ZombieMotoquero`, fábricas y colecciones defensivas en `Mapa`) está en [explicaciones.md](explicaciones.md).

## Verificación

```bash
wollok test -p ./   # 107 tests unitarios y de integración
wollok lint -p ./   # Validación estática (sin errores ni warnings)
```
