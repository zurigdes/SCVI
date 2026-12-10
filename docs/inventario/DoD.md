# Definition of Done (DoD) - Subsistema de Inventario

**Equipo:** González de Santiago Zurisadai (Scrum Master), Islas López Isis Jezabel, González Saucedo Oscar
**Versión:** 2.0 | **Fecha:** 10-12-2026

Una historia de usuario (HU) está **terminada** solo si cumple los siete puntos. Si le falta uno, no cuenta para
el sprint. Los puntos 1 a 7 son los de la Unidad 1 del curso (sección 1.4.8); debajo de cada uno anotamos cómo lo
revisamos en Inventario.

| # | Criterio | Cómo lo revisamos |
|---|---|---|
| 1 | El código compila con `./mvnw clean verify` sin errores ni advertencias nuevas. | GitHub Actions corre el comando en cada PR hacia `main`. |
| 2 | Existe al menos una prueba automatizada por criterio de aceptación, y todas pasan. | Cada criterio Dado/Cuando/Entonces de la HU tiene su prueba (JUnit 5, y Mockito cuando hay dependencias). La prueba se escribe con las tres partes `// Dado`, `// Cuando`, `// Entonces` (patrón AAA, Unidad 3). |
| 3 | El código sigue las convenciones de Java y Spring acordadas. | `CONVENCIONES.md`: nombres en español, Javadoc con `@author`, inyección por constructor, excepciones propias del módulo y reglas de bitácora. |
| 4 | Lo revisó al menos una persona distinta de quien lo escribió. | PR aprobado por otro integrante del equipo antes de integrarlo. |
| 5 | La HU está en **Terminado** en Taiga y tiene sus commits vinculados. | Los commits llevan el id de la HU, por ejemplo `feat(inventario): INV-05 baja lógica de artículo`, y la tarjeta enlaza el PR. |
| 6 | La documentación mínima está actualizada. | README y, si cambió la API, la tabla de endpoints. Si cambió la BD, un script nuevo y numerado en `scvi/sql/`. |
| 7 | No queda código comentado en la rama principal. | Se revisa en el PR. |

## Acuerdos del equipo para cumplirla

- Cada HU se trabaja en su propia rama `feature/INV-XX-descripcion` que sale de `main` y vuelve por PR (GitHub Flow).
- Si se reutiliza código de otra persona se conserva su `@author` y se agrega el propio.
- No se modifica código de Compras ni de Ventas. Si una HU necesita algo de ellos, se acuerda primero entre equipos.

## Firmas

| Integrante | Firma | Fecha |
|---|---|---|
| González de Santiago Zurisadai | | |
| Islas López Isis Jezabel | | |
| González Saucedo Oscar | | |
