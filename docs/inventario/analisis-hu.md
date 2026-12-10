# Análisis de historias de usuario - Inventario

**Fecha:** 10-12-2026 | **Fuente:** `huINVENTARIO` (INV-01 a INV-14) y el código de la rama de trabajo.

## 1. Estado por historia

| HU | Nombre | Responsable | Estado del código | Pruebas actuales | Qué falta |
|---|---|---|---|---|---|
| INV-01 | Registrar bodega | Equipo 3 / Equipo 1 | Hecho | Ninguna | Pruebas de servicio |
| INV-02 | Registrar almacén | Equipo 3 / Equipo 1 | Hecho | Ninguna | Pruebas; script SQL de `Almacen` (no existía) |
| INV-03 | Registrar anaqueles | Zurisadai | No iniciado | - | Todo |
| INV-04 | Registrar artículos | Equipo 3 | Hecho | 10 | - |
| INV-05 | Dar de baja artículo | Isis | Parcial: existe el campo `activo`, no hay operación de baja | - | Endpoint de baja lógica y pruebas |
| INV-06 | Modificar precio/costo | Oscar | Hecho (`PUT /articulos/{id}/precio-costo`) | Ninguna | Pruebas |
| INV-07 | Registrar llegada | Equipo 3 / Equipo 1 | Hecho | 13 | - |
| INV-08 | Costo por restock | Oscar | Hecho dentro de la recepción | Ninguna específica | Pruebas; script de `HistorialPrecioCosto` (no existía) |
| INV-09 | Traspasos | **Sin asignar** | No iniciado | - | Asignar responsable |
| INV-10 | Inventario físico | Zurisadai | No iniciado | - | Todo |
| INV-11 | Ajuste de inventario | Isis | Hecho | 34 | - |
| INV-12 | Consultar inventario | Zurisadai | No iniciado (solo hay listado completo) | - | Filtros y marca de caducidad |
| INV-13 | Reportes | Equipo 1 | Hecho (5 reportes) | Ninguna | Pruebas |
| INV-14 | Alertas de bajo stock | Isis | Parcial: existe el reporte `bajo-stock` | - | Bandera visible en el listado |

## 2. Dependencias que afectan el orden

- **INV-10 depende de INV-09** según la propia HU, y además dice "aplica a bodega y almacén". Hoy el stock es un
  solo número por artículo (`Articulo.existencias`), así que no hay stock por ubicación que contar.
- **INV-03** es la que introduce la ubicación física (anaquel en una bodega o almacén). Sin ella, INV-09 e INV-10
  no tienen dónde guardar el stock por lugar.
- Orden sugerido: INV-03 → INV-09 → INV-10. INV-05, INV-12 e INV-14 no dependen de ellas y pueden ir en paralelo.

## 3. Pendientes de refinamiento (los que ya marcaba el documento de HU)

| Pendiente | Propuesta para decidir en equipo |
|---|---|
| ¿INV-06 e INV-08 son la misma? | Mantenerlas separadas: el código ya las separa por `origen` (`MANUAL` y `RESTOCK`) en el mismo historial. |
| Criterio de "baja salida" (INV-13) | El código recibe `diasSinSalida` como parámetro; falta acordar el valor por defecto. |
| INV-14: ¿tiempo real o periódico? | Tiempo real: se calcula al consultar comparando `existencias < existenciasMinimas`. No requiere un proceso programado. |
| Modelo de anaqueles (INV-03) | Una sola tabla `Anaquel` con llave opcional a `Bodega` o a `Almacen` (exactamente una de las dos). |

## 4. Criterios de aceptación en formato Dado/Cuando/Entonces

La Unidad 3 pide este formato porque cada criterio se convierte en una prueba. Se reescriben solo las HU que
faltan por terminar; las demás se pasan a Taiga con el mismo formato.

**INV-03 Registrar anaqueles**
- Dado que existe la bodega 1, cuando registro un anaquel con pasillo "A" y estante "3" en esa bodega, entonces se guarda asociado a la bodega.
- Dado que no existe el almacén 99, cuando registro un anaquel en él, entonces el sistema responde 404.
- Dado un anaquel sin bodega ni almacén (o con ambos), cuando lo registro, entonces el sistema responde 400.

**INV-05 Dar de baja un artículo**
- Dado un artículo activo, cuando lo doy de baja con un motivo, entonces queda `activo = false` y no se borra.
- Dado un artículo dado de baja, cuando intento registrar una llegada o un ajuste, entonces el sistema lo rechaza.
- Dado un artículo dado de baja, cuando consulto su historial, entonces sigue disponible.

**INV-10 Realizar inventario físico**
- Dado un artículo con 10 existencias en el sistema, cuando capturo un conteo de 8, entonces el sistema muestra una diferencia de -2.
- Dado un conteo capturado, cuando lo consulto, entonces aparece la fecha, el encargado y la ubicación (bodega o almacén).
- Dado un artículo inexistente, cuando capturo su conteo, entonces el sistema responde 404.

**INV-12 Consultar inventario**
- Dados artículos de varias marcas, cuando filtro por marca, entonces solo aparecen los de esa marca con sus existencias.
- Dado un perecedero que caduca en 15 días, cuando consulto, entonces aparece marcado como próximo a caducar.
- Dado un filtro sin coincidencias, cuando consulto, entonces el sistema regresa una lista vacía (no un error).

**INV-14 Alertas de bajo stock**
- Dado un artículo con existencias menores a su mínimo, cuando consulto el listado, entonces aparece con `bajoStock = true`.
- Dado un artículo que vuelve a quedar sobre su mínimo por una recepción, cuando consulto, entonces la bandera desaparece sola.
