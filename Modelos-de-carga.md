# Modelos de carga

## Modelo cerrado (closed model) vs. modelo abierto (open model)

k6, por defecto con el executor de VUs y duración que usamos, funciona como
un **modelo cerrado**: un número fijo de "usuarios virtuales" (VUs) ejecuta
iteraciones en bucle, y cada VU espera a que termine su petición anterior
antes de lanzar la siguiente. Esto significa que, si el sistema se vuelve
lento, el *throughput* (peticiones por segundo) baja automáticamente, porque
los VUs quedan "atascados" esperando respuesta.

Un **modelo abierto** (open model), en cambio, dispara peticiones a una tasa
fija por segundo (RPS) sin importar si las respuestas anteriores ya llegaron
o no — más parecido a tráfico real de usuarios independientes que no se
coordinan entre sí. k6 permite este modelo con el executor
`constant-arrival-rate` / `ramping-arrival-rate`, que no usamos en esta
entrega (todos nuestros escenarios usan VUs looping, modelo cerrado).

## VUs vs. RPS: por qué importa la diferencia

En un modelo cerrado, un p95 "bueno" puede estar ocultando saturación: si el
sistema se vuelve lento, cada VU simplemente completa menos iteraciones por
segundo, así que el *throughput total* baja pero la latencia por petición
individual no necesariamente se dispara tanto como lo haría bajo tráfico real
independiente. Por eso comparamos también el **throughput** (`http_reqs.rate`)
entre baseline, load y stress, no solo el p95.

## Escenarios usados en esta entrega

| Escenario | Executor | VUs | Duración |
|---|---|---|---|
| Baseline | Looping VUs (cerrado) | 20 constantes | 5 min |
| Load | Looping VUs (cerrado), rampa | 0 → 200 | 14 min |
| Stress | Looping VUs (cerrado), rampa | 200 → 600 | 10 min |
| Verificación de negocio (CI) | Shared iterations | 20, 480 iteraciones compartidas | ~2.4 s |

Ver [[Plan de pruebas]] para el detalle de SLO/SLA por escenario.