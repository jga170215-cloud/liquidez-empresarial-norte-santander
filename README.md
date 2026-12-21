# Análisis de Liquidez y Riesgo de Impago en Pymes de Norte de Santander (2025)

![Estado del Proyecto](https://shields.io)
![Herramientas](https://shields.io)
![Enfoque](https://shields.io)

---

## 1. Resumen Ejecutivo y Problema de Negocio

En regiones con alta dinámica fronteriza y volatilidad cambiaria como **Norte de Santander (Colombia)**, la gestión del capital de trabajo es crítica para la supervivencia de las **Pequeñas y Medianas Empresas (Pymes)**, que suelen tener menor margen de maniobra financiera que las grandes corporaciones.

Este proyecto diagnostica la capacidad de pago a corto plazo de las **Pymes formales** del departamento en el **periodo fiscal 2025**, transformando estados financieros públicos en inteligencia de negocios accionable para:

* **Proveedores y distribuidores:** Evaluar el riesgo de impago antes de otorgar ventas a crédito (cartera comercial) a Pymes locales.
* **Entidades financieras y cooperativas:** Ajustar modelos de riesgo crediticio enfocados en el segmento Pyme regional.
* **Gerentes y contadores (Benchmarking):** Comparar la liquidez de una Pyme frente al promedio de su sector económico (CIIU).

### Pregunta Principal de Investigación (Enfoque SMART)
> *"¿Qué Pymes vigiladas por la Supersociedades en Norte de Santander presentan mayor riesgo de iliquidez a corto plazo (Razón Corriente < 1) según los estados financieros reportados bajo NIIF para el periodo fiscal 2025?"*

---

## 2. Stack Tecnológico y Metodología

Proyecto desarrollado aplicando el flujo de trabajo de **Data Analytics Essentials (Cisco Networking Academy)**:

1. **Extracción y Limpieza (Microsoft Excel):** Descarga, filtrado regional (`NORTE DE SANTANDER`) y segmentación por tamaño empresarial (**Pymes**), tratamiento de valores nulos, estandarización de códigos CIIU y validación de ecuaciones contables.
2. **Modelado y Consulta (SQL / SQLite):** Creación de un modelo relacional uniendo tres informes financieros mediante la llave primaria (`NIT`) para el cálculo automatizado de indicadores y clasificación de niveles de riesgo.
3. **Visualización y Storytelling (Tableau Public):** Diseño de un tablero interactivo para explorar la liquidez de las Pymes por municipio y sector económico.

---

## 3. Arquitectura de Datos y Fuentes

* **Fuente oficial:** Sistema Integrado de Información Societaria (SIIS) - Superintendencia de Sociedades de Colombia (Corte 2025).
* **Tipo de análisis:** Descriptivo y Diagnóstico.

### Modelo Relacional (Esquema Estrella)
Se cruzan tres tablas principales para conectar la liquidez estática con la eficiencia operativa de cada Pyme:

* **`caratula` (Dimensión Empresas):** `nit` (PK), `ciiu`, `municipio`.
* **`datoslimpios210030` (Estado de Situación Financiera):** `nit` (PK/FK), `efectivo_y_equivalentes`, `cuentas_por_cobrar`, `inventarios`, `activos_corrientes`, `pasivos_corrientes`.
* **`datoslimpios310030` (Estado de Resultados Integral):** `nit` (PK/FK), `ingresos_ordinarios`, `costo_de_ventas`, `ganancia_neta`.

### Métricas Financieras Calculadas

| Indicador | Fórmula Contable | Propósito Analítico |
| :--- | :--- | :--- |
| **Capital de Trabajo Neto** | $\text{Activo Corriente} - \text{Pasivo Corriente}$ | Mide el excedente operativo en pesos para cubrir deudas a corto plazo. |
| **Razón Corriente** | $\frac{\text{Activo Corriente}}{\text{Pasivo Corriente}}$ | Evalúa la cobertura general de obligaciones a corto plazo. |
| **Prueba Ácida** | $\frac{\text{Activo Corriente} - \text{Inventarios}}{\text{Pasivo Corriente}}$ | Mide la liquidez inmediata sin depender de la venta de mercancía. |
| **Rotación de Inventarios (Días)** | $\left(\frac{\text{Inventarios}}{\text{Costo de Ventas}}\right) \times 365$ | Diagnostica si la iliquidez se debe a mercancía estancada. |

---

## 4. Alcance y Limitaciones de los Datos

Para garantizar el rigor metodológico y contable, se documentan las siguientes limitaciones propias de la fuente:

* **Segmentación exclusiva a Pymes vigiladas:** El análisis excluye a las grandes empresas (cuyas estructuras de capital distorsionarían los promedios regionales) y a las microempresas o comercios informales que no cumplen topes de reporte ante Supersociedades.
* **Corte estático (2025):** Los saldos reflejan la situación al 31 de diciembre de 2025, sin capturar fluctuaciones de flujo de caja en meses intermedios.
* **Vencimientos internos:** El Pasivo Corriente agrupa obligaciones menores a 12 meses sin detallar qué porcentaje es exigible de inmediato (ej. 15 días) frente a plazos mayores.

---

## 5. Avances y Hoja de Ruta

- [x] **Fase 1 (Planeación):** Definición de pregunta de negocio, métricas NIIF y arquitectura relacional enfocada en Pymes.
- [x] **Fase 2 (Excel):** Limpieza, filtrado de Pymes y validación contable del dataset de Norte de Santander (2025).
- [x] **Fase 3 (SQL):** Scripts de `JOIN`, protección contra divisiones por cero (`NULLIF`), cálculo de ratios financieros y categorización de riesgo.
- [ ] **Fase 4 (Tableau):** Publicación del tablero interactivo y conclusiones ejecutivas *(En progreso)*.

---

## Autor

**Jessica Gabriela Alexandra Blanco**  
*Estudiante de Gestión Contable y de Información Financiera | Analista de Datos en formación*  
[LinkedIn](https://linkedin.com) | [Correo Electrónico](mailto:jga170215@gmail.com)


