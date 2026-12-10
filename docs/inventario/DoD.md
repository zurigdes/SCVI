# Definition of Done (DoD) - Equipo de Inventario

**Sistema de Compra, Venta e Inventario (SCVI)**
**Equipo:** González de Santiago Zurisadai (Scrum Master), Islas López Isis Jezabel, González Saucedo Oscar
**Versión:** 2.0 | **Fecha:** 10 de diciembre de 2026

Esta DoD aplica a cada historia de usuario (HU) del módulo de Inventario. Se basa en la DoD propuesta en la
Unidad 1 del curso y en las reglas de `CONVENCIONES.md`. Si una HU no cumple todos los puntos, **no está
terminada** y no se cuenta en el sprint.

## Lista de verificación

### 1. Código
- [ ] La HU se trabajó en su propia rama: `feature/INV-XX-descripcion-corta` (sección 16 de CONVENCIONES.md).
- [ ] Los commits siguen Conventional Commits e incluyen el id de la HU. Ejemplo: `feat(inventario): INV-05 dar de baja un artículo`.
- [ ] El proyecto compila con `./mvnw clean verify` sin errores.
- [ ] Se respetan las convenciones del grupo: nombres en español, inyección por constructor, paquetes del subsistema.
- [ ] No queda código comentado, `System.out.println` ni credenciales en el código.
- [ ] No se modificó ningún archivo de Compras ni de Ventas.

### 2. Pruebas
- [ ] Existe **al menos una prueba automatizada por HU** (JUnit 5; Mockito si hay dependencias que simular).
- [ ] Si la HU tiene varios criterios de aceptación, se prueba como mínimo el caso exitoso y un caso de error.
- [ ] Todas las pruebas pasan en local y en GitHub Actions.
- [ ] El nombre de cada prueba describe el comportamiento esperado, por ejemplo `darDeBaja_articuloInexistente_lanzaExcepcion`.

### 3. Manejo de errores
- [ ] Las reglas de negocio que fallan lanzan una excepción propia del módulo (no `RuntimeException` genérica).
- [ ] El manejador de excepciones del módulo convierte cada excepción en un código HTTP claro (400, 404 o 409) sin mostrar el stack trace.
- [ ] La bitácora (Log4j 2) usa parámetros `{}` y no registra datos sensibles.

### 4. Documentación
- [ ] Las clases y métodos públicos nuevos tienen Javadoc con `@author`.
- [ ] Si se reutiliza código de otra persona, se conserva su `@author` y se agrega el propio.
- [ ] Si cambió la API, se actualizó la tabla de endpoints en el README.
- [ ] Si cambió la base de datos, se agregó un script numerado en `scvi/sql/` y se anotó en el README.

### 5. Revisión e integración
- [ ] Se abrió un pull request que menciona la HU, y lo aprobó al menos un compañero distinto del autor.
- [ ] La HU está en **Terminado** en Taiga y la tarjeta de Trello está en **Hecho**, con el enlace al PR.

## Qué cambió respecto a la versión anterior

Se agregaron cuatro puntos que no estaban por escrito: una rama por HU, al menos una prueba por HU, excepciones
propias del módulo y la revisión por PR antes de integrar. La idea es evitar historias "casi listas" sin pruebas
ni documentación.

## Firmas del equipo

| Integrante | Firma | Fecha |
|---|---|---|
| González de Santiago Zurisadai | | |
| Islas López Isis Jezabel | | |
| González Saucedo Oscar | | |
