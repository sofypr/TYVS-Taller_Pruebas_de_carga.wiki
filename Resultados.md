# Resultados

Todas las corridas se ejecutaron localmente (Windows 11, Java 21, Maven
3.9.16, k6 v2.2.0) contra `http://localhost:8080`, salvo donde se indique
que es una corrida de CI.

## Resumen comparativo (Baseline / Load / Stress)

| Escenario | VUs máx. | Duración | p95 cliente (k6) | p99 cliente | Error rate HTTP | Requests totales |
|---|---|---|---|---|---|---|
| Baseline | 20 | 5 min | 2.79 ms | — | 0% | 3,483,468 |
| Load | 200 | 14 min | 30.97 ms | — | 0% | 8,902,682 |
| Stress | 600 | 10 min | 78.73 ms | — | 0.0037% (223/5,992,940) | 5,992,940 |

Ambos umbrales del SLO (p95 < 300 ms, p99 < 800 ms) se cumplieron en los tres
escenarios. El p95 creció de forma no lineal: ~11x de baseline a load, ~2.5x
adicional de load a stress (~28x acumulado). Aunque ningún umbral se
incumplió en estas corridas puntuales, la tendencia anticipa saturación con
carga sostenida mayor — ver PERF-02 en `defectos.md`.

## Observabilidad: cliente vs. servidor (escenario Load)

Se comparó el p95 reportado por k6 (lado cliente) contra el p95 real medido
por el servidor vía Actuator/Prometheus (`http_server_requests_seconds{quantile="0.95"}`)
durante la misma corrida de `load`:

| Fuente | p95 | p99 |
|---|---|---|
| Cliente (k6) | 30.97 ms | — |
| Servidor (Actuator) | 22.00 ms | 54.51 ms |
| **Diferencia** | **~8.97 ms** | — |

La diferencia corresponde al tiempo de red y de espera en cola antes de que
un hilo del servidor atendiera la petición. En un ambiente local (sin
latencia de red real), ~9 ms es razonable y no indica saturación severa. En
un entorno con saturación real, el p95 del cliente se dispararía muy por
encima del p95 del servidor — esa sería la señal de que las peticiones
esperan en cola más de lo que tardan en procesarse.

## Defectos y hallazgos

El detalle completo, con evidencia, causa raíz y estado, está en
[defectos.md](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga/blob/master/defectos.md).
Resumen:

| ID | Escenario | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| PERF-01 | Stress | register_failed < 1% | 24.73% (IDs no idempotentes entre corridas) | Abierto |
| PERF-02 | Baseline→Load→Stress | p95 estable | Crecimiento ~28x (2.79ms→78.73ms), apunta a falta de connection pooling | Abierto |
| PERF-03 | CI (verificación de negocio) | register_failed < 1% | 63.75% → 0% tras ajustar `--iterations` e `ID_BASE` | Resuelto |

## Verificación de resultado de negocio (CI)

Última corrida en verde en GitHub Actions (`perf-tests #4`, `Success`,
1m 40s), con 480 iteraciones sobre el dataset `voters.csv`, sin colisión de
IDs con el paso de baseline gracias a `--env ID_BASE=700000000`. Ver el
detalle de la corrida en la pestaña
[Actions](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga/actions)
del repositorio.

<img width="1919" height="819" alt="image" src="https://github.com/user-attachments/assets/ad25f758-d936-4923-a7c6-606a9799cc58" />

## Escenarios no ejecutados

`spike` y `soak` quedaron fuera de esta entrega por límite de tiempo — ver
[[Mejoras propuestas]].