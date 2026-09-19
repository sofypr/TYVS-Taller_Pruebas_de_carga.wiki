# Taller de Pruebas de Carga y Rendimiento — Registraduría

Wiki del equipo para el taller de **Testing y Validación de Software**,
Universidad de La Sabana.

**Equipo:** Sofy Alejandra Prada Murillo y Juan Camilo Estévez
**Repositorio:** [TYVS-Taller_Pruebas_de_carga](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga) (fork de [CesarAVegaF312/TYVS-Taller_Pruebas_de_carga](https://github.com/CesarAVegaF312/TYVS-Taller_Pruebas_de_carga))
**Sistema bajo prueba:** Registraduría (Spring Boot + H2), endpoint `POST /register`
**Herramienta de carga:** [k6](https://k6.io)

## Objetivo

Evaluar el comportamiento del sistema Registraduría bajo distintos niveles de
carga (baseline, load, stress), verificar el cumplimiento de los SLO definidos,
identificar cuellos de botella y documentar los defectos encontrados —
tanto en el sistema bajo prueba como en el diseño de las propias pruebas.

## Contenido de esta Wiki

- [[Tipos de pruebas]]
- [[Modelos de carga]]
- [[Plan de pruebas]]
- [[Ejecución]]
- [[Resultados]]
- [[Conclusiones técnicas]]
- [[Mejoras propuestas]]
- [[Reflexión final]]

## Enlaces relacionados

- [defectos.md](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga/blob/master/defectos.md) — registro completo de defectos
- [README.md](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga/blob/master/README.md) — análisis de resultados y matriz de pruebas
- [Pipeline de CI (GitHub Actions)](https://github.com/sofypr/TYVS-Taller_Pruebas_de_carga/actions)