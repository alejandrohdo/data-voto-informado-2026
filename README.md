# 🇵🇪 Data Abierta Voto Informado - Elecciones Perú 2026

Este repositorio contiene la base de datos de candidatos procesada más completa para las **Elecciones Generales de Perú 2026**. Toda la información ha sido extraída de fuentes oficiales (JNE y ONPE) y convertida a formato **Markdown** para facilitar su uso en sistemas de Inteligencia Artificial (RAG), análisis de datos y transparencia ciudadana.

## 📊 Estadísticas del Dataset
El repositorio incluye información detallada de **9,149 candidatos** a nivel nacional:

| Categoría | N° Candidatos |
| :--- | :--- |
| 🗳️ **Diputados** | 5,613 |
| 🏛️ **Senadores (Nacional y Regional)** | 2,900 |
| 🌍 **Parlamento Andino** | 528 |
| 👤 **Presidentes y Vicepresidentes** | 108 |

## 📂 Estructura de la Data
El repositorio se organiza en dos niveles de profundidad:

- **`/conocimiento`**: Contiene los 9,149 perfiles individuales crudos. Cada archivo `.md` incluye trayectoria, formación y datos de lista.
- **`/data_curada`**: Información procesada y optimizada para asistentes de IA (RAG). Incluye:
  - `00_*.md`: Reportes estadísticos globales (Deudores SUNAT, rankings de ingresos, candidatos jóvenes y reelecciones).
  - `/senado` y `/diputados`: Perfiles agrupados por regiones para búsquedas rápidas.
  - `INFO_ENLACES_OFICIALES.md`: Directorio de enlaces seguros a ONPE y JNE.

## 🚀 Cómo usar esta data
Este dataset es ideal para:
- Alimentar asistentes IA (OpenAI Assistants, Claude, etc.) por medio de RAG.
- Análisis de "puertas giratorias" y trayectoria de candidatos.
- Creación de plataformas de visualización de datos electorales.

## ⚖️ Fuente y Licencia
La data proviene del portal **Voto Informado (JNE)** y **ONPE**. Este es un proyecto de datos abiertos para la democratización de la información electoral.

---
*Compilado por [@alejandrohdo](https://github.com/alejandrohdo)*
