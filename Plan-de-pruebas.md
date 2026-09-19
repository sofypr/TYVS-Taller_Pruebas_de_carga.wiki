# Plan de pruebas

## Objetivo del plan

Verificar que el endpoint `POST /register` del sistema Registraduría cumple
los SLO definidos bajo distintos niveles de carga, e identificar defectos de
rendimiento y de diseño de las pruebas mismas.

## SLA / SLO definidos

| Métrica | Umbral (SLO) |
|---|---|
| Latencia p95 | < 300 ms |
| Latencia p99 | < 800 ms |
| Tasa de error (`http_req_failed`) | < 1% |
| Tasa de resultado de negocio incorrecto (`register_failed`) | < 1% |

Estos umbrales están codificados como `thresholds` directamente en los
scripts de k6 (`perf/scripts/register_person_k6.js` y
`register_voter_k6.js`), así que cualquier ejecución que los incumpla termina
con código de salida distinto de 0 — esto es lo que usa el pipeline de CI
como *gate* de aprobación.

## Alcance

- **Endpoint bajo prueba:** `POST /register`
- **Escenarios ejecutados:** Baseline, Load, Stress, Verificación de resultado
  de negocio (ver [[Tipos de pruebas]])
- **Fuera de alcance en esta entrega:** Spike, Soak (documentados como
  pendientes en [[Mejoras propuestas]])

## Riesgos identificados antes de ejecutar

- El acceso a datos (`RegistryRepository`) abre una conexión JDBC nueva por
  cada operación, sin *connection pooling* — riesgo de degradación bajo
  carga sostenida.
- La base de datos H2 vive en memoria mientras el proceso esté vivo: los
  datos de prueba no son idempotentes entre corridas si no se reinicia el
  servicio o se desplaza el rango de IDs (`ID_BASE`).
- Los datasets de referencia (`voters.csv`) son finitos: hay que dimensionar
  las corridas para no exceder su tamaño ni colisionar con datos de otras
  corridas.

Estos tres riesgos terminaron siendo exactamente los tres hallazgos
documentados en `defectos.md` (PERF-01, PERF-02 y PERF-03) — ver [[Resultados]].

## Ambiente de pruebas

- **Local:** Windows 11, Java 21 (Temurin), Maven 3.9.16, k6 v2.2.0,
  servicio Spring Boot corriendo en `localhost:8080`.
- **CI:** GitHub Actions (`ubuntu-latest`), servicio levantado en el mismo
  runner efímero, k6 instalado por descarga directa del binario.