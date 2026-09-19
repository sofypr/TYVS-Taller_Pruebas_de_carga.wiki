# Tipos de pruebas

Este taller cubre los siguientes tipos de pruebas de rendimiento sobre el
endpoint `POST /register` del sistema Registraduría:

## Baseline (línea base)

Carga liviana y constante (20 VUs) para establecer el comportamiento "normal"
del sistema sin presión. Sirve como punto de referencia para comparar el
resto de escenarios.

## Load (carga)

Simula el tráfico esperado en condiciones normales de operación, con una
rampa de VUs hasta un nivel moderado-alto (200 VUs en nuestras pruebas).
Verifica que el sistema cumpla el SLO bajo la carga que se espera en producción.

## Stress (estrés)

Lleva el sistema más allá de su capacidad esperada (hasta 600 VUs) para
encontrar el punto de quiebre: dónde empieza a degradarse la latencia o a
aumentar la tasa de error.

## Spike (pico) — no ejecutado en esta entrega

Simula un aumento súbito y breve de tráfico (ej. una campaña viral). Mide
qué tan rápido el sistema se recupera después del pico.

## Soak (resistencia) — no ejecutado en esta entrega

Carga moderada sostenida durante un periodo largo (horas). Busca fugas de
memoria o degradación progresiva que solo aparecen con el tiempo.

## Verificación de resultado de negocio

Complementa las pruebas de latencia: valida que, además de responder rápido,
el sistema devuelva el resultado de negocio correcto (`VALID`, `UNDERAGE`,
`DEAD`, `INVALID_AGE`) para cada caso, usando el script `register_voter_k6.js`
contra un dataset de referencia (`perf/data/voters.csv`).

---

En nuestra entrega ejecutamos **baseline, load, stress y verificación de
resultado de negocio**. Ver [[Ejecución]] para el detalle de cómo se corrió
cada uno y [[Resultados]] para las métricas obtenidas.