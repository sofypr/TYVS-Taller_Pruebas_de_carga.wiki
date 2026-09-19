# Conclusiones técnicas

## El sistema es funcionalmente estable bajo carga

En ninguno de los tres escenarios ejecutados (baseline, load, stress) el
sistema devolvió errores HTTP significativos: la tasa de fallo real
(`http_req_failed`) se mantuvo en 0% en baseline y load, y en apenas
0.0037% en stress (223 de 5.99 millones de peticiones). El servicio no se
cae ni deja de responder incluso a 600 VUs concurrentes.

## La latencia crece, pero se mantiene dentro del SLO — por ahora

El p95 pasó de 2.79 ms (baseline) a 78.73 ms (stress), un crecimiento de
~28x. Aunque el umbral definido (p95 < 300 ms) nunca se incumplió en estas
corridas, el patrón de crecimiento no es lineal respecto al número de VUs,
lo que es consistente con un recurso compartido que se satura progresivamente
— en este caso, la ausencia de *connection pooling* en `RegistryRepository`
(cada petición abre y cierra su propia conexión JDBC). Con carga sostenida
mayor o un `soak test` más largo, es razonable esperar que el umbral sí se
incumpla.

## Los "defectos" más costosos de encontrar fueron de la prueba, no del sistema

Dos de los tres hallazgos documentados (PERF-01 y PERF-03) no son fallas del
sistema bajo prueba, sino problemas de diseño de las pruebas mismas: datos
no idempotentes entre corridas (H2 en memoria) y datasets finitos que se
agotan o colisionan con datos de corridas previas. Esto refuerza una lección
central del taller: **un servicio que responde rápido pero con datos de
prueba mal diseñados puede parecer roto sin estarlo** — y viceversa, un
falso positivo de rendimiento puede ocultar temporalmente un problema real
si no se investiga la causa con cuidado.

## Cliente y servidor pueden medir cosas distintas

Comparar el p95 de k6 (30.97 ms) contra el p95 real del servidor vía
Actuator/Prometheus (22.00 ms) mostró una diferencia de ~9 ms atribuible a
red y cola de espera — pequeña en este ambiente local, pero es exactamente
la métrica que hay que vigilar en producción: si esa brecha crece mucho más
que el propio tiempo de procesamiento del servidor, es la señal más
temprana de saturación, antes incluso de que el p95 del cliente rompa el SLO.

## El pipeline de CI expone problemas que las corridas manuales esconden

Automatizar la verificación de resultado de negocio en GitHub Actions
reveló un defecto (PERF-03) que no era evidente corriendo las pruebas
manualmente en secuencias más largas: el pipeline corre baseline y
verificación de negocio sobre el mismo servicio sin reiniciarlo, algo que en
las corridas manuales locales se evitaba reiniciando el servicio "por
costumbre" entre pruebas. Esto demuestra el valor de tener el pipeline como
*gate* automático, no solo como conveniencia.