# Mejoras propuestas

## Al sistema bajo prueba

- **Agregar connection pooling** (ej. HikariCP) en `RegistryRepository` en
  vez de abrir una conexión JDBC nueva por operación. Es la causa más
  probable del crecimiento no lineal de latencia observado (PERF-02), y el
  cambio de mayor impacto esperado antes de correr un `soak test`.
- Repetir `load` y `stress` después del cambio para cuantificar la mejora
  real en p95/p99, y actualizar la tabla comparativa en [[Resultados]].

## A las pruebas y el pipeline

- **Ejecutar `spike` y `soak`**, que quedaron fuera de esta entrega por
  límite de tiempo, para completar la cobertura de escenarios que pide el
  taller y detectar problemas que solo aparecen con carga sostenida
  prolongada (fugas de memoria, degradación progresiva).
- **Hacer que `register_person_k6.js` genere IDs verdaderamente únicos por
  ejecución** (ej. usando un timestamp o UUID como semilla) en vez de un
  rango fijo, para eliminar de raíz el problema de datos no idempotentes
  documentado en PERF-01, sin depender de reiniciar el servicio a mano.
- **Automatizar el reinicio del servicio entre escenarios en las corridas
  locales**, con un script que levante y tumbe el proceso de Spring Boot
  antes de cada `k6 run`, para no depender de hacerlo manualmente y evitar
  el error humano que causó parte de PERF-03.
- **Agregar el escenario `stress` al pipeline de CI** (actualmente el
  workflow solo corre `baseline` + verificación de negocio, por el tiempo
  que tomaría `load` completo). Podría correr en un job aparte, disparado
  solo manualmente o en una ejecución nocturna, tal como sugiere el propio
  workflow en sus comentarios.
- **Migrar las acciones deprecadas del workflow** (`setup-java@v4` →
  `@v5`, Node.js 20 → 24) señaladas como warnings en las ejecuciones de
  GitHub Actions, para evitar que el pipeline se rompa cuando GitHub retire
  el soporte.

## A la documentación

- Agregar capturas de pantalla del dashboard de Actions con las corridas en
  verde a esta Wiki, como evidencia visual adicional.
- Documentar en `defectos.md` un cuarto hallazgo si se llega a correr
  `soak`: comparar la latencia al inicio vs. al final de una corrida
  prolongada, siguiendo el ejemplo `PERF-03` del profesor en la plantilla
  original.