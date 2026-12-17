# 📊 Análisis de Liquidez y Riesgo de Impago Empresarial en Norte de Santander

![Estado del Proyecto](https://shields.io)
![Herramientas](https://shields.io)
![Enfoque](https://shields.io)

## 📌 1. Resumen Ejecutivo y Problema de Negocio
En regiones con alta dinámica fronteriza y volatilidad cambiaria como **Norte de Santander (Colombia)**, la gestión del capital de trabajo es crítica para la supervivencia empresarial. 

Este proyecto tiene como objetivo diagnosticar la capacidad de pago a corto plazo del tejido empresarial formal del departamento, transformando estados financieros públicos en inteligencia de negocios accionable para:
* **Proveedores y distribuidores:** Evaluar el riesgo antes de otorgar ventas a crédito (cartera comercial).
* **Entidades financieras y cooperativas:** Ajustar modelos de riesgo crediticio regional.
* **Gerentes y contadores (Benchmarking):** Comparar la liquidez de una empresa frente al promedio de su sector económico.

### 🎯 Pregunta Principal de Investigación (Enfoque SMART)
> *"¿Qué sectores económicos de las empresas vigiladas por la Supersociedades en Norte de Santander presentan mayor riesgo de iliquidez a corto plazo (Razón Corriente < 1) según los estados financieros reportados bajo NIIF en los últimos periodos fiscales?"*

---

## 🛠️ 2. Stack Tecnológico y Metodología
Proyecto desarrollado aplicando el flujo de trabajo de **Data Analytics Essentials (Cisco Networking Academy)**:

1. **Extracción y Limpieza (Microsoft Excel):** Descarga, filtrado regional (`NORTE DE SANTANDER`), tratamiento de valores nulos, estandarización de códigos CIIU y validación de ecuaciones contables.
2. **Modelado y Consulta (SQL):** Creación de un modelo relacional uniendo tres reportes financieros mediante llaves compuestas (`NIT` + `Año`) para el cálculo automatizado de indicadores.
3. **Visualización y Storytelling (Tableau Public):** Diseño de un dashboard interactivo para explorar la liquidez por municipio, sector económico y tamaño de empresa.

---

## 🗄️ 3. Arquitectura de Datos y Fuentes
* **Fuente oficial:** Sistema Integrado de Información Societaria (SIIS) - Superintendencia de Sociedades de Colombia / Portal de Datos Abiertos.
* **Tipo de análisis:** Descriptivo y Diagnóstico.

### Modelo Relacional (Esquema Estrella)
Se cruzarán tres tablas principales para conectar la liquidez estática con la eficiencia operativa:

* **`DIM_EMPRESAS` (Carátula):** `nit` (PK), `razon_social`, `municipio`, `codigo_ciiu`, `sector_economico`, `grupo_niif`.
* **`FACT_SITUACION_FINANCIERA` (Balance General):** `nit` (PK/FK), `anio_corte` (PK), `efectivo_equivalentes`, `cuentas_por_cobrar`, `inventarios_corrientes`, `activo_corriente_total`, `pasivo_corriente_total`.
* **`FACT_RESULTADOS_INTEGRAL` (Estado de Resultados):** `nit` (PK/FK), `anio_corte` (PK), `ingresos_ordinarios`, `costo_ventas`, `ganancia_neta`.

### 📐 Métricas Financieras Calculadas
* **Capital de Trabajo Neto:** ActivoCorriente-PasivoCorriente
* **Razón Corriente:** ActivoCorrientePasivoCorriente *(Evalúa la cobertura general de deudas a corto plazo)*
* **Prueba Ácida:** ActivoCorriente-InventariosPasivoCorriente *(Evalúa la liquidez inmediata sin depender de la venta de mercancía)*
* **Rotación de Inventarios (Días):** InventariosCostodeVentas365 *(Diagnostica si la iliquidez se debe a mercancía estancada)*

---

## ⚠️ 4. Alcance y Limitaciones de los Datos
Para garantizar el rigor metodológico, se documentan las siguientes limitaciones propias de la fuente:
1. **Sesgo de tamaño:** Solo reportan empresas que cumplen los topes de vigilancia de Supersociedades (medianas y grandes empresas). No incluye microempresas ni comercio informal.
2. **Corte estático:** Los saldos reflejan la situación al 31 de diciembre de cada año, sin capturar fluctuaciones de flujo de caja en meses intermedios.
3. **Vencimientos internos:** El Pasivo Corriente agrupa obligaciones menores a 12 meses sin detallar qué porcentaje es exigible de inmediato (ej. 15 días) frente a plazos mayores.

---

## 🚀 5. Avances y Resultados *(Se actualizará por fases)*
* [x] **Fase 1 (Planeación):** Definición de pregunta de negocio, métricas NIIF y arquitectura relacional.
* [ ] **Fase 2 (Excel):** Limpieza y preparación del dataset de Norte de Santander *(En progreso)*.
* [ ] **Fase 3 (SQL):** Scripts de creación de tablas, `JOINs` y cálculo de ratios financieros.
* [ ] **Fase 4 (Tableau):** Publicación del dashboard interactivo y conclusiones ejecutivas.

---

## 👤 Autor
**Jessica Gabriela Alexandra Blanco**  
*Estudiante de Gestión Contable y de Información Financiera | Analista de Datos en formación*  
🔗 www.linkedin.com/in/jessica-blanco-r3612  | 📧 jga170215@gmail.com

