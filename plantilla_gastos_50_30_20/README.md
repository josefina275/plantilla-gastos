# Plantilla de gastos personales (50-30-20) para Google Sheets

Esta plantilla está pensada para controlar tus gastos mensuales usando la regla:

- **50% Necesidades**
- **30% Deseos**
- **20% Ahorro/Deuda**

## Cómo verla rápido (en menos de 2 minutos)

1. Entra a [Google Sheets](https://sheets.google.com) y crea una hoja en blanco.
2. Ve a **Archivo > Importar > Subir**.
3. Arrastra `02_Transacciones.csv` y elige **Insertar hoja(s) nueva(s)**.
4. Repite para `03_Resumen_Mensual.csv` y `01_Config.csv`.
5. Renombra las pestañas exactamente así:
   - `Transacciones`
   - `Resumen_Mensual`
   - `Config`
6. Abre la pestaña `Resumen_Mensual`: ahí ya verás los cálculos 50-30-20.

> Si al importar no aparecen bien las fórmulas, revisa la configuración regional de la hoja:
> **Archivo > Configuración > Configuración regional** (España / Latinoamérica suelen usar `;` en fórmulas).

## Cómo descargarla

### Opción 1: Descargar desde este repositorio

Si estás en terminal dentro del proyecto, puedes copiar la carpeta completa con:

```bash
cp -r plantilla_gastos_50_30_20 ~/Descargas/
```

O crear un ZIP para compartir:

```bash
zip -r plantilla_gastos_50_30_20.zip plantilla_gastos_50_30_20/
```

### Opción 2: Descargarla ya cargada desde Google Sheets

Cuando ya tengas la plantilla abierta en Google Sheets:

1. Ve a **Archivo > Descargar**.
2. Elige el formato que prefieras:
   - **Microsoft Excel (.xlsx)**
   - **Valores separados por comas (.csv, hoja actual)**
   - **PDF** (si solo quieres imprimir/compartir)

> Nota: Google Sheets descarga en CSV solo la hoja activa; para llevarte todo junto usa **.xlsx**.

## Archivos incluidos

1. `01_Config.csv`
   - Porcentajes base de la metodología 50-30-20.
   - Catálogo sugerido de categorías.
2. `02_Transacciones.csv`
   - Registro de movimientos (ingresos y gastos).
   - Incluye una columna `Mes` para poder resumir por mes con fórmulas.
3. `03_Resumen_Mensual.csv`
   - Calcula ingreso mensual real.
   - Calcula presupuesto objetivo por cada bloque (50/30/20).
   - Compara gasto real contra presupuesto/meta.

## Cómo usarla en Google Sheets

1. Crea una hoja nueva en Google Sheets.
2. Importa cada CSV como una hoja separada:
   - `01_Config.csv` -> hoja `Config`
   - `02_Transacciones.csv` -> hoja `Transacciones`
   - `03_Resumen_Mensual.csv` -> hoja `Resumen_Mensual`
3. Verifica que los nombres de hoja queden exactamente como se indica arriba.
4. En `Transacciones`, agrega tus movimientos en nuevas filas.
5. En `Resumen_Mensual`, duplica la fila 2 para cada nuevo mes.

## Recomendaciones

- Registra **todos** los ingresos y gastos para que el resumen funcione bien.
- Para gastos de deuda (tarjeta/préstamo), usa categoría **Ahorro/Deuda**.
- Si tu cuenta usa configuración regional con punto y coma (`;`) en fórmulas, reemplaza comas por `;`.
- Si quieres ajustar la regla (ej. 60-20-20), cambia porcentajes en `Config` y edita las fórmulas de presupuesto en `Resumen_Mensual`.

## Indicadores clave del resumen

- **Balance Necesidades** = Presupuesto Necesidades - Gasto Necesidades.
- **Balance Deseos** = Presupuesto Deseos - Gasto Deseos.
- **Diferencia vs Meta Ahorro/Deuda** = Ahorro/Deuda Real - Meta Ahorro/Deuda.

Valores positivos indican buen cumplimiento del objetivo.
