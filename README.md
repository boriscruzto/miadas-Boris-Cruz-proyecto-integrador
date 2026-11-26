# miadas-Boris-Cruz-proyecto-integrador
Proyecto Integrador Módulo: Preparación, Recopilación y Análisis Exploratorio de Datos · MIADAS 2da versión
# Proyecto Integrador: Análisis Exploratorio y Calidad de Datos de Tráfico de Red (UNSW-NB15)

**Programa:** Maestría en Inteligencia Artificial y Ciencia de Datos (MIADAS - 2da versión) · UMSA  
**Módulo:** Preparación, Recopilación y Análisis Exploratorio de Datos  
**Docente:** M.Sc. Marcelo Pinto Macedo  
**Autor:** Boris Iván Cruz Torrico  

## 1. Conjunto de Datos
* **Nombre:** UNSW-NB15 Network Intrusion Dataset
* **Fuente:** Australian Centre for Cyber Security (ACCS) - UNSW Canberra (obtenido vía Kaggle API: `mrwellsdavid/unsw-nb15`).
* **Volumen:** 2,540,047 registros crudos (49 variables) integrados desde 4 archivos CSV (~559 MB). Tras la limpieza y eliminación de 480,632 duplicados exactos (18.92%), el dataset consolidado cuenta con **2,059,415 registros únicos**.
* *Nota:* Debido al tamaño de los archivos fuente (>500 MB), el notebook descarga los datos automáticamente mediante `kagglehub` para garantizar reproducibilidad sin alojar archivos pesados en GitHub.

## 2. Pregunta de Negocio
Los Centros de Operaciones de Seguridad (SOC) enfrentan una alta fatiga de alertas debido al volumen masivo de tráfico diario. Este proyecto analiza el conjunto de datos **UNSW-NB15** para responder:

> *¿Qué protocolos de red y servicios concentran la mayor proporción de ataques en el conjunto de datos UNSW-NB15, y cuáles son las categorías de intrusión más frecuentes para priorizar las reglas de detección y bloqueo en el firewall?*

## 3. Contenido del Repositorio
* `Proyecto_Integrador_UNSW_NB15_Final.ipynb`: Notebook ejecutado en Google Colab con la recopilación, limpieza documentada, análisis exploratorio (EDA), evaluación bajo la norma ISO/IEC 25012 y conclusiones.
* `Reporte_Calidad_ISO_25012.pdf`: Documento técnico con la evaluación de calidad de datos y registro de decisiones.
* `Presentacion_Proyecto_UNSW_NB15.pdf`: Presentación ejecutiva (10 diapositivas) para la defensa en la Sesión 12.

## 4. Principales Hallazgos
* **Proporción de tráfico:** 95.16% Normal vs. 4.84% Ataques (99,643 eventos maliciosos).
* **Protocolos más atacados:** TCP (54.4%) y UDP (33.2%) suman el 87.6% de las intrusiones.
* **Servicios objetivo:** Servicios no estandarizados (`no_especificado`, 51.3%), seguidos por DNS (20.5%), HTTP (18.4%) y SMTP (4.9%).
* **Categorías críticas:** Exploits (27.7%), Generic (25.5%) y Fuzzers (21.9%).

## 5. Referencias (APA 7)
* International Organization for Standardization. (2008). *Software engineering — Software product Quality Requirements and Evaluation (SQuaRE) — Data quality model* (ISO/IEC Standard No. 25012). https://iso.org
* Moustafa, N., & Slay, J. (2015). UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set). *2015 Military Communications and Information Systems Conference (MilCIS)*, 1–6. https://doi.org
