# Ejecución

## Local (manual)

**Paso 1.** Clonar el repositorio y ubicarse en la raíz.

**Paso 2.** Levantar el servicio bajo prueba:

`cd registraduria`

`mvn -DskipTests spring-boot:run`


**Paso 3.** Verificar que responde:

`curl.exe http://localhost:8080/actuator/health`


**Paso 4.** Desde la raíz del repo, ejecutar cada escenario con k6:

`k6 run --env BASE_URL=http://localhost:8080/ --env SCENARIO=baseline perf/scripts/register_person_k6.js`

`k6 run --env BASE_URL=http://localhost:8080/ --env SCENARIO=load perf/scripts/register_person_k6.js`

`k6 run --env BASE_URL=http://localhost:8080/ --env SCENARIO=stress perf/scripts/register_person_k6.js`


**Paso 5. Importante:** reiniciar el servicio (Ctrl+C y volver a levantarlo)
entre corridas, porque la base H2 vive en memoria y reutilizar IDs genera
falsos `DUPLICATED` (ver PERF-01 en `defectos.md`).

**Paso 6.** Los resúmenes de cada corrida quedan en
`perf/results/summary-<escenario>.json` (no se versionan en git — ver el
`.gitignore`, están excluidos a propósito por su tamaño).

## Observabilidad del servidor (cliente vs. servidor)

Para comparar el p95 medido por k6 (cliente) contra el p95 real del servidor,
se consultó el endpoint de Prometheus durante la corrida de `load`:

`curl.exe -s "http://localhost:8080/actuator/prometheus" | findstr http_server_requests_seconds`


Esto expone los percentiles configurados (`quantile="0.95"`, `quantile="0.99"`)
directamente medidos en el servidor, a diferencia de `/actuator/metrics/...`
que solo da conteo, total y máximo. Ver el detalle en [[Resultados]].

## CI (GitHub Actions)

El workflow `.github/workflows/perf.yml` automatiza baseline + verificación
de negocio en cada ejecución manual (`workflow_dispatch`) o pull request:

**Paso 1.** Compila el servicio (`mvn package`).

**Paso 2.** Lo levanta en segundo plano en el mismo runner y espera a que
responda `/actuator/health`.

**Paso 3.** Instala k6 (descarga directa del binario de GitHub Releases — el
método original vía `apt` + keyserver GPG falló en el runner, ver detalle
abajo).

**Paso 4.** Corre baseline (`register_person_k6.js`) y verificación de
negocio (`register_voter_k6.js`).

**Paso 5.** Publica los `summary-*.json` como artefacto descargable.

Se dispara manualmente desde **Actions → perf-tests → Run workflow**.

### Ajustes que tuvimos que hacer al workflow original

- **Instalación de k6:** el método original (`apt-get` + keyserver GPG) falla
  en el runner por un problema de conectividad de `dirmngr`. Se cambió por
  descarga directa del binario desde GitHub Releases.
- **Verificación de negocio:** el dataset `voters.csv` (512 filas) se agotaba
  y colisionaba con IDs generados en el paso anterior de baseline (mismo
  servicio, sin reiniciar). Se ajustó a `--vus 20 --iterations 480` (menor
  que el dataset) y se agregó `--env ID_BASE=700000000` para desplazar el
  rango de IDs y evitar la colisión. Ver PERF-03 en `defectos.md`.