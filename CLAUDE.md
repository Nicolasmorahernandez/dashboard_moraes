# CLAUDE.md

## Qué es

Dashboard financiero de MORAES Leather Goods (venta de artículos de cuero por Amazon y canal directo). Streamlit + Plotly, lee datos en vivo de Google Sheets. Desplegado en Streamlit Cloud: https://dashboardmoraes26.streamlit.app

## Stack

Python / Streamlit / Plotly / gspread / pandas. Sin base de datos: la fuente de verdad son dos Google Sheets (IDs en `constants.py`, con override vía `st.secrets`).

## Estructura

- `app.py` — todo el layout: CSS (tema oscuro "cuero", reglas mobile atadas al DOM de Streamlit), KPIs, P&L en cascada, desglose por canal, inventario, gráficos. Español en UI y nombres de variables.
- `data.py` — funciones `cargar_*` (una por pestaña del Sheet, `@st.cache_data(ttl=300)`) y `ajustar_inventario_con_ventas`.
- `auth.py` — `autenticar()`: service account desde `st.secrets` (Cloud), o token OAuth local (`token.pickle` / `credentials.json`, gitignoreados).
- `constants.py` — IDs de los Sheets y `SKU_MAP` (SKUs de Amazon → SKU interno).
- `pages/1_Precios.py` — página de precios y rentabilidad por producto; lee y **escribe** la hoja `MORAES_precios_ok` (pestaña Modelo). Lógica pura (parseo, réplica de fórmulas para vista previa, diff de cambios) en `precios.py`.
- `crear_hoja_costos.py` — script one-off que crea la hoja "Costos Amazon" de auditoría.

## Fuentes de datos (Google Sheets)

1. **"flujo de cajas"** (`SHEET_FINANZAS_ID`): pestañas Gastos Operativos, Ventas, Márgenes, Inventario. Las cabeceras reales empiezan en filas distintas (`head=2..4` según pestaña) y hay filas de totales/leyendas que se filtran a mano.
2. **Sheet Amazon** (`SHEET_AMAZON_ID`): Ventas Amazon y Gastos Amazon (fees, montos negativos).
3. **"MORAES_precios_ok"** (`SHEET_PRECIOS_ID`, override `sheet_precios_id`): parámetros en B4:B16/E5:E15, productos desde fila 19. La app solo escribe celdas de entrada (C, E, F, J y parámetros) que no tengan fórmula; los cálculos los hace el Sheet. Chequea conflictos antes de escribir. Excepción deliberada: el precio retail (J) y los precios por volumen (L,N,P,S,T,U,V) se pueden fijar por producto/cuero (los niveles por volumen se piden como margen deseado: precio = costo ÷ (1 − margen), redondeado); el número reemplaza la fórmula del Sheet y, al dejar un precio por volumen vacío, se restaura `=ROUND(J×%)`. Secret opcional `clave_precios` protege el guardado.

## Decisiones clave

- **Stock desde la hoja** (dic 2026, reemplaza el stock dinámico de jul 2026): el stock mostrado es la columna `Stock (ajustable)` de la pestaña Inventario, tal cual. Motivo: tras las ferias el dueño dejó esa pestaña como stock real (feria: llevado − vendido; 434/432/5252 y 5231 ajustados a mano; 5231 tiene Comprado=0). Las ventas nuevas ya no descuentan solas: hay que actualizar la hoja. Filas sin SKU (Luxury Keychain) se identifican por Producto.
- **Doble escenario**: toggle "Proyectado" (asume todo cobrado/pagado) vs caja real (`Cobrado` en ventas, `Pagado` en gastos).
- **Atribución de canal**: gastos con Canal "Ambos" se reparten proporcional al ingreso de cada canal.
- Los montos llegan como texto con `$`/`,` y se limpian con regex en cada `cargar_*`.

## Comandos

- Correr local: `streamlit run app.py` (necesita `credentials.json` OAuth; no hay credenciales en el repo).
- No hay tests ni linter configurados. Deploy = push a `main` (Streamlit Cloud redespliega solo).

## Convenciones

- Commits estilo conventional (`feat:`, `style(mobile):`, …), mensajes en español o inglés indistinto.
- Variables con prefijo `_` para cálculos intermedios de una sección.
- El CSS mobile depende de clases internas del DOM de Streamlit (frágil ante upgrades de Streamlit).
