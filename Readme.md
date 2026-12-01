# Tarea 11. Configuración y carga de datos — ParguelaPlus S.L.

Repositorio correspondiente a la práctica de **Sistemas de Gestión Empresarial (SXE)** — CFGS DAM 2 (Curso 2026–2027), sobre la base de datos **`Real2`** en Odoo 19 para **ParguelaPlus S.L.**

> **Nota sobre las imágenes:** El directorio `imagenes/` contiene **66 capturas** (`imagen.png` y `2.png` a `66.png`). En este documento se enlazan las capturas clave requeridas en cada apartado (ajusta el número exacto `imagenes/X.png` si alguna captura corresponde a otro archivo dentro de la carpeta).

## Estructura del repositorio

```text
sxe_tarea11/
├── README.md
├── imagenes/                  # 66 capturas del proceso (imagen.png, 2.png - 66.png)
└── datos/
    ├── importacion/           # Ficheros CSV/XLSX preparados con IDs externos
    └── exportacion/           # Exportaciones XLSX y fichero reducido para gestoría
```

## 1. Ejercicio 1. Dependencias

Al instalar **Facturación** y consultar los módulos instalados tras quitar el filtro *Aplicaciones* y filtrar por *Instalado*:

- Aplicaciones adicionales instaladas en el supuesto: **Contactos**, **Ventas**, **Compras** e **Inventario** (evitando instalar módulos innecesarios).

![Módulos instalados tras instalar Facturación](imagenes/imagen.png)

## 2. Ejercicio 2. Configuración

Configuración realizada sobre la compañía **ParguelaPlus S.L.** (con prefijo `ES` en el NIF, moneda `EUR`, datos de contacto y dirección completa):

- **Datos de la empresa:** configurados en *Ajustes → Usuarios y compañías → Compañías*.
  - ![Datos de la empresa](imagenes/6.png)
- **Ajustes de facturación:** localización fiscal de España (plan contable de PYMEs) e impuestos predeterminados configurados en *Facturación → Configuración → Ajustes*.
  - ![Ajustes de facturación](imagenes/7.png)
- **Cuenta bancaria:** IBAN configurado en el diario de tipo Banco en *Facturación → Configuración → Diarios*.
  - ![Diario de banco con IBAN](imagenes/8.png)
- **Funciones contables:** activado el permiso técnico *Mostrar todas las funciones contables* (*Show Full Accounting Features*) en el usuario con modo desarrollador activo, recargando la sesión para acceder a cuentas contables y asientos.
  - ![Usuario con funciones contables activadas](imagenes/9.png)
- **Diseño de facturas:** `[PENDIENTE DE COMPLETAR]` Indica el estilo elegido y la verificación de datos fiscales en la cabecera/pie del documento.

## 3. Ejercicio 3. Importación

Orden de carga seguido para evitar referencias inexistentes o duplicados:

1. Etiquetas de contacto (`id`, `name`).
2. Empresas y autónomos —clientes y proveedores— (con ID externo `parguela_...`, `is_company`, `vat` con prefijo `ES`, dirección, etiquetas `category_id`, etc.).
3. Personas de contacto (`id` `parguela_k...`, enlace a empresa mediante `parent_id/id`).
4. Categorías de producto con cuentas contables de ingresos (grupo 70) y gastos (grupo 60) según el Plan General Contable.
5. Productos (`default_code`, `id` `parguela_...`, tipo, control de stock, categoría `categ_id`, precios, impuestos de venta/compra y proveedor habitual).
6. Ajustes manuales posteriores a la importación (unidad de medida de `SV-001` en horas, composición del pack `KIT-001`, posiciones fiscales —como *Recargo de Equivalencia* con detección automática activada y operaciones intracomunitarias—).

### Errores encontrados en los datos y cómo se resolvieron

- Detalla aquí las incidencias detectadas en la hoja de cálculo o en las pruebas de importación (codificación, separadores, NIF, cuentas, IDs externos, etc.) y cómo las corregiste.
- Ficheros importados conservados en `datos/importacion/`: `[PENDIENTE DE COMPLETAR — listar ficheros]`.

### Capturas del Ejercicio 3

- ![Lista de contactos cargada](imagenes/15.png)
- ![Lista de productos cargada](imagenes/20.png)
- ![Categoría de producto con sus cuentas contables](imagenes/25.png)
- ![Producto con sus impuestos, proveedor y pestaña contable](imagenes/30.png)

## 4. Ejercicio 4. Numeración

- Continuación de la serie de facturas emitidas de octubre de ParguelaPlus S.L. (`F2026-0101` a `F2026-0106`), dejando la serie preparada para que la siguiente confirmada sea `F2026-0107`.

![Secuencia de numeración F2026-0101 a F2026-0106](imagenes/35.png)

## 5. Ejercicio 5. Facturas

- **Copia de seguridad previa:** Confirma el nombre y fecha del duplicado de la base de datos realizado antes de confirmar las facturas (`real_antes_facturas`).
- **Facturas emitidas (`F2026-0101` a `F2026-0106`):** introducidas en orden de número y fecha, revisando recargo de equivalencia (5,2 %) donde correspondía, operación intracomunitaria (0 %) y totales frente a la tabla del apartado 7.
- **Facturas recibidas (verificadas en el proceso):**
  - `FACTU/2026/10/0001` — **Marta Gómez Fernández** (Ref. `MG-2026-041`): base `250,00 €`, IVA `21% S`, retención IRPF `15%` (`-37,50 €`), total `265,00 €`, estado *Pendiente de pago* (según hoja de cálculo).
  - `FACTU/2026/10/0002` — **Telecomunicaciones Vigo S.L.** (Ref. `TV-26-10-0093`, 5 oct): cuenta `628000 Suministros`, impuesto `21% S` (sin retención de IRPF al ser S.L.), base `89,00 €`, total `107,69 €`, estado *Registrado / PAGADO*.
  - `FACTU/2026/10/0003` — **Licencias Atlántico S.L.** (Ref. `LA/2026/0458`, 3 oct): líneas en cuenta `600000`, impuesto `21% B` (sin recargo de equivalencia), base `1.468,00 €`, IVA `308,28 €`, total `1.776,28 €`, estado *Registrado / PAGADO*.
  - `FACTU/2026/10/0004` — **Inmobiliaria Bouzas S.L.** (Ref. `AL-2026-10`, 1 oct): cuenta `621000 Arrendamientos y cánones`, impuestos `21% S` y `19% Retención IRPF alquileres` (`-209,00 €`), base `1.100,00 €`, total `1.122,00 €`, estado *Registrado / PAGADO*.
  - `FACTU/2026/10/0005` — **Infodistribución Galicia S.A.** (Ref. `ID-77812`, 1 oct): tres líneas de mercancía en cuenta `600000` con `21% B` y `5.2% RE`, base `5.635,00 €`, total `7.111,37 €` (con RE del 5,2 % aplicado sobre mercaderías; en la tabla del enunciado figuraba `6.818,35 €` sin incluir el recargo), estado *Registrado / PAGADO*.

### Capturas del Ejercicio 5

- ![Lista de facturas emitidas con números seguidos](imagenes/40.png)
- ![Factura emitida en PDF](imagenes/42.png)
- ![Factura con recargo de equivalencia](imagenes/44.png)
- ![Factura intracomunitaria](imagenes/46.png)
- ![Lista de facturas recibidas con referencias](imagenes/50.png)
- ![Factura recibida con retención IRPF](imagenes/52.png)

## 6. Ejercicio 6. Exportación y verificación

Exportaciones en formato `.xlsx` guardadas en `datos/exportacion/`, incluyendo una exportación reducida para la gestoría aplicando minimización de datos (RGPD):

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :--- | :--- | :--- |
| Clientes | `[PENDIENTE]` | `[PENDIENTE]` | `[PENDIENTE DE COMPLETAR]` |
| Proveedores | `[PENDIENTE]` | `[PENDIENTE]` | `[PENDIENTE DE COMPLETAR]` |
| Personas de contacto | `[PENDIENTE]` | `[PENDIENTE]` | `[PENDIENTE DE COMPLETAR]` |
| Productos | `[PENDIENTE]` | `[PENDIENTE]` | `[PENDIENTE DE COMPLETAR]` |
| Facturas emitidas | `6` (cabeceras) | `6` | Sin diferencia (numeradas `F2026-0101` a `F2026-0106`) |
| Facturas recibidas | `5` (cabeceras) | `5` | Sin diferencia (5 proveedores contabilizados) |

- **Verificación de tres contactos al azar (NIF, dirección, teléfono):** `[PENDIENTE DE COMPLETAR]`.
- **Suma de totales de facturas emitidas en Odoo frente a la tabla del apartado 7:** `[PENDIENTE DE COMPLETAR]`.
- **Exportación para la gestoría:** `[PENDIENTE DE COMPLETAR — indicar fichero y campos exportados (ej. nombre, NIF y dirección)]`.

## 7. Ejercicio 7. Módulo adicional

- **Módulo elegido:** `[PENDIENTE DE COMPLETAR — Proyectos / Punto de venta / Empleados]`.
- **Motivo de elección y encaje en Odoo 19 Community:** `[PENDIENTE DE COMPLETAR]`.
- **Datos introducidos del supuesto:** `[PENDIENTE DE COMPLETAR]`.

![Configuración y datos del módulo adicional](imagenes/64.png)

## 8. Copia final

- **Nombre del fichero:** `Real2_2026-12-01_13-07-35.zip` (6,25 MB comprimidos / 34,86 MB descomprimidos; contiene `dump.sql`, `manifest.json` y `filestore/`).
- **Fecha de generación:** `2026-12-01` (`13:07:35`).
- **Entrega:** subido al aula virtual (no incluido en el repositorio GitHub).

## 9. Incidencias

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| `2026-12-01` | Retención del 15 % aplicada en línea de factura de Telecomunicaciones Vigo S.L. (`TV-26-10-0093`) | Impuesto de retención asignado indebidamente a una sociedad mercantil de telecomunicaciones | Se eliminó la retención dejando solo `21% S` antes de confirmar y registrar el pago |
| `2026-12-01` | Factura de alquiler de Inmobiliaria Bouzas S.L. (`AL-2026-10`) con cuenta `600000` y retención del 15 % | Cuenta contable por defecto y porcentaje de retención incorrectos para arrendamiento | Se cambió la cuenta a `621000 Arrendamientos y cánones` y la retención al `19%` junto con `21% S` antes de confirmar |
| `2026-12-01` | Diferencia en el total de la factura de Infodistribución Galicia S.A. (`ID-77812`) respecto a la tabla guía (`6.818,35 €` vs `7.111,37 €`) | La tabla del enunciado no sumaba el 5,2 % de Recargo de Equivalencia aplicable a compras de mercaderías | Se mantuvo el `21% B` + `5.2% RE` en las 3 líneas de mercaderías conforme al régimen fiscal aplicable |

## 10. Declaración de uso de IA

- **Herramienta utilizada:** Asistente de IA (Gemini).
- **Para qué se usó:** revisión guiada de pantallas de facturación, comprobación de cuentas contables, impuestos (IVA, recargo de equivalencia e IRPF), estructura de copia de seguridad `.zip` y redacción inicial de este `README.md`.
- **Qué se revisó o cambió de su salida:** `[PENDIENTE DE COMPLETAR — indica qué comprobaste por tu cuenta, qué datos ajustaste en Odoo y qué completaste manualmente en este documento]`.