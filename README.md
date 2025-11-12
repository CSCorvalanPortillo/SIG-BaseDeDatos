# Sistema de Información Geográfica (SIG)

Proyecto grupal desarrollado para la materia **Estructura y Base de Datos** de la **Universidad Tecnológica Nacional (INSPT)**.  
El trabajo consistió en el **análisis y diseño conceptual** de una base de datos a partir de un caso propuesto, aplicando el modelo Entidad–Relación (DER) y su correspondiente Modelo Relacional (MR).



## 🎯 Objetivo del trabajo

Analizar los requerimientos del **Ministerio de Medio Ambiente** para desarrollar un **Sistema de Información Geográfica (SIG)** que permita registrar y consultar información sobre:
- Ríos y afluentes  
- Montes y sistemas montañosos  
- Provincias  
- Satélites encargados del monitoreo geológico  

El objetivo fue **identificar entidades, relaciones, cardinalidades y atributos** para construir un modelo de datos coherente, normalizado y justificadamente estructurado.



## 🧩 Contenido del proyecto

| Archivo | Descripción |
|----------|--------------|
| `Trabajo Practico - DER y MR 2.pdf` | Enunciado original del caso y consignas del TP. |
| `TP_GRUPAL_SIG.drawio` | Diagrama Entidad–Relación (DER) y Modelo Relacional. |
| `DICCIONARIO SIG.pdf` | Diccionario de datos y justificación de relaciones. |



## 🗂️ Estructura del modelo

El modelo contempla las siguientes **entidades principales**:
- **Río** – con sus afluentes, provincias bañadas y longitud de tramos.  
- **Monte** – con altura, origen (volcánico o plegamiento) y provincias en que se encuentra.  
- **Sistema Montañoso** – agrupación de montes, con orientación, longitud y altura máxima.  
- **Provincia** – con nombre y número de habitantes.  
- **Satélite** – responsable del monitoreo de ríos y montes.

Se establecieron relaciones de tipo **1:N**, **N:M** y **recursivas**, justificadas en el documento final:
- `bania` (Río ↔ Provincia)  
- `afluente` (Río ↔ Río)  
- `ocupa` (Sistema Montañoso ↔ Provincia)  
- `pertenece` (Sistema Montañoso ↔ Monte)  
- `encuentra` (Monte ↔ Provincia)  
- `monitorea` (Satélite ↔ Río/Monte)



## 🧠 Justificación metodológica

El proceso de diseño siguió las etapas:
1. **Análisis semántico del enunciado.**
2. **Identificación de entidades, atributos y claves.**
3. **Definición de relaciones y cardinalidades.**
4. **Derivación del modelo relacional.**
5. **Construcción del diccionario de datos.**
6. **Documentación y validación del modelo.**



## 🧑‍💻 Integrantes del grupo

- **Carla Corvalán Portillo**  
- **Pablo Gustavo García**
- **Yaritza Noemí Tamara Torres**


## 🏫 Institución

**Universidad Tecnológica Nacional – Instituto Nacional Superior del Profesorado Técnico (UTN-INSPT)**  
Materia: *Estructura y Base de Datos*  
Docentes: *Juan Roclaw* – *Jonathan Pecora*  
Año: 2025



## 📷 Vista previa del modelo

![Modelo Entidad–Relación](Modelo_ER.png)



## 🧩 Tecnologías y herramientas
- **Draw.io** (diagramación del modelo)
- **Microsoft Word / PDF** (documentación)
- **Modelado Entidad–Relación (DER)** y **Modelo Relacional (MR)**



## 💬 Reflexión final
Este trabajo permitió aplicar principios de **modelado conceptual y normalización** sobre un caso realista.  
La correcta definición de entidades y relaciones asegura integridad referencial y escalabilidad en el diseño de una futura base de datos geográfica.
