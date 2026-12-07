##  Dashboard interactivo
[# retencion-clientes-ecommerce](https://datastudio.google.com/reporting/5cf17c6f-b559-43e3-855f-873a94403e2b)
# Retención de clientes en e-commerce

Proyecto de análisis y predicción de abandono de clientes en una tienda e-commerce.

**Autores:** Leonel Maguiña Gonzales y Astry Aliaga Marcatoma

## Contenido del repositorio
- `E Commerce Dataset.xlsx`: base de datos original.
- `Proceso_CRISP_DM.ipynb`: notebook con el proceso de análisis (Google Colab).
- `tablero_clientes.csv`: base final usada en el dashboard (incluye probabilidad y nivel de riesgo de churn).
- `Tablero_Interactivo.png`: captura del dashboard.

## Hallazgos principales
- Se analizaron 5,630 clientes, con una tasa de churn de 16.84%.
- 910 clientes están en riesgo alto de abandono.
- Los clientes nuevos son los más vulnerables: en el mes 0 el churn ronda el 53%.
- Los clientes que presentaron una queja abandonan más (32%) que los que no (11%).
- Mobile Phone es la categoría con mayor churn (27%), y Cash on Delivery y E-wallet son los métodos de pago con mayor abandono.

## Gobierno de datos

### 1. Roles y responsabilidades

 Dueño del dato: Leonel Maguiña Gonzales | Define qué datos se usan, para qué y quién puede acceder |
 Custodio del dato: Astry Aliaga Marcatoma | Vela por la calidad, documenta las bases y el diccionario de datos |
 Analista de datos: Leonel Maguiña Gonzales y Astry Aliaga Marcatoma | Limpieza y modelo en Colab, y construcción del dashboard |
 Consumidores: Raúl López Amesquita y Omar Castañeda Rodriguez 
 
### 2. Calidad de los datos
- Registros: 5,630 clientes y 22 variables.
- Valores nulos en la base final: 0.
- Identificador único por cliente: CustomerID.
- Tipos de datos definidos: numéricos y categóricos.
- Rangos validados: Prob_Churn entre 2 y 97; Churn solo toma los valores 0 o 1.
- Regla de negocio: Nivel_Riesgo se clasifica en Bajo, Medio y Alto según Prob_Churn.

### 3. Seguridad y privacidad
- La base no contiene datos personales: los clientes se identifican solo con un ID numérico.
- El dashboard se comparte con permiso de Lector; solo los autores tienen permiso de Editor.
- El repositorio es público únicamente porque los datos están anonimizados.

### 4. Trazabilidad y linaje del dato
E Commerce Dataset.xlsx - Proceso_CRISP_DM.ipynb - tablero_clientes.csv - Google Sheets - Looker Studio
- Versionado: GitHub guarda el historial de cada cambio.
- Fuente de datos del dashboard: Google Sheets tablero_clientes.

### 5. Ciclo de vida y actualización
- Frecuencia propuesta: actualización mensual de la base y recálculo de probabilidades.
- Los errores se corrigen en el notebook y se vuelve a generar el CSV, nunca directamente en el dashboard.

## Impacto esperado en el negocio
- **Antes:** el abandono se detectaba cuando el cliente ya se había ido.
- **Ahora:** el equipo cuenta con una lista priorizada de clientes en riesgo alto (910) y filtros para segmentarlos.
- **Acciones propuestas:**
  - Campaña de bienvenida y seguimiento para clientes con menos de 3 meses de antigüedad.
  - Atención prioritaria a clientes que presentaron una queja.
  - Incentivos para clientes que pagan con Cash on Delivery o E-wallet.

## Alineación del proyecto
| Identificar clientes con riesgo de abandono | Probabilidad y nivel de riesgo por cliente | Tabla de clientes prioritarios en el dashboard |
| Entender las causas del abandono | Análisis de churn por antigüedad, categoría, pago y quejas | Gráficos del dashboard |
| Facilitar la toma de decisiones | Dashboard interactivo con filtros | Enlace de Looker Studio |
