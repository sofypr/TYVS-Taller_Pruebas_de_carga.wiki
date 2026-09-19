# Reflexión final

## ¿Qué métrica fue más sensible al aumento de carga?

La **latencia p95** fue la métrica más sensible, con diferencia. Creció
~28x entre baseline (2.79 ms) y stress (78.73 ms), mientras que la tasa de
error HTTP real se mantuvo prácticamente en cero en todo momento
(0% → 0.0037%). Si solo hubiéramos monitoreado la tasa de error, el sistema
habría parecido "perfecto" incluso a 600 VUs — la latencia fue la que
realmente mostró que el sistema se acerca a un límite de recursos.

## ¿Cuál fue el cuello de botella?

Con base en el código fuente (`RegistryRepository.getConnection()` abre una
conexión JDBC nueva por cada operación, sin *connection pooling*) y el
patrón de crecimiento no lineal de la latencia observado entre escenarios,
el cuello de botella más probable es el **acceso a datos sin pool de
conexiones**. No llegamos a confirmarlo agregando HikariCP y volviendo a
medir (queda como mejora propuesta), pero la evidencia indirecta —
crecimiento de latencia proporcional a la carga sin que suba la tasa de
error— es consistente con esa hipótesis.

## ¿Qué cambiaríamos si repitiéramos el taller?

- **Empezaríamos por automatizar el reinicio del servicio entre corridas**
  desde el primer momento, en vez de descubrir el problema de datos no
  idempotentes (PERF-01) a mitad de camino. Nos habría ahorrado tiempo y
  varias corridas repetidas.
- **Correríamos el pipeline de CI mucho antes**, no al final. El defecto
  PERF-03 (colisión de IDs entre pasos del mismo workflow) solo apareció al
  automatizar, y si lo hubiéramos hecho desde el principio habríamos podido
  dimensionar mejor los datasets de prueba desde el inicio.
- **Incluiríamos `spike` y `soak` desde el plan inicial** en vez de dejarlos
  como pendientes, para tener una cobertura completa de los cinco tipos de
  prueba que cubre el taller y no solo tres.
- **Mediríamos observabilidad del servidor (Actuator/Prometheus) desde la
  primera corrida**, no solo en `load`. Habría sido útil tener ese punto de
  comparación también en baseline y stress.

## Aprendizaje principal del equipo

El hallazgo más valioso del taller no fue un defecto del sistema, sino
darnos cuenta de que **una prueba de carga mal diseñada puede generar
falsos positivos indistinguibles de un defecto real** hasta que se
investiga la causa con cuidado (PERF-01 y PERF-03 son ejemplos directos de
esto). Aprender a diferenciar "el sistema falló" de "la prueba está mal
diseñada" — y a documentar ambos casos con la misma rigurosidad — nos
parece la