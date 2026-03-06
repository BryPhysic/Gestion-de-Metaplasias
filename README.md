# 🔬 Gestión de Metaplasias

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.29-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLOv8-00BFFF)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-v1.0--alpha-orange)]()
[![Pathology AI](https://img.shields.io/badge/Computational-Pathology-green)]()

</div>

---

## 📋 Resumen / Abstract

### 🇪🇸 Español

**Gestión de Metaplasias** es una plataforma clínica de patología computacional diseñada para apoyar el diagnóstico y seguimiento de la metaplasia intestinal gástrica en entornos hospitalarios de Latinoamérica. El sistema integra detección automatizada mediante un modelo **YOLOv8** personalizado, clasificación semi-automática según el **Sistema Sydney Actualizado**, gestión integral de datos de pacientes y generación de reportes clínicos estandarizados en formato PDF. La arquitectura está construida sobre **Streamlit**, **PyTorch** y **Ultralytics**, con una interfaz intuitiva orientada al patólogo clínico.

La hoja de ruta doctoral del proyecto contempla la integración de **modelos fundacionales de patología computacional** (UNI, Virchow2, CONCH, PathOrchestra, TITAN), técnicas de segmentación avanzada con **SAM 2**, generación automática de conclusiones clínicas con **modelos de lenguaje multimodales**, y validación clínica multicéntrica con publicación en revistas científicas indexadas.

### 🇬🇧 English

**Gestión de Metaplasias** is a computational pathology clinical platform designed to support the diagnosis and monitoring of gastric intestinal metaplasia in Latin American hospital settings. The system integrates automated detection using a custom **YOLOv8** model, semi-automatic classification according to the **Updated Sydney System**, comprehensive patient data management, and standardized clinical report generation in PDF format. The architecture is built on **Streamlit**, **PyTorch**, and **Ultralytics**, with an intuitive interface oriented toward the clinical pathologist.

The doctoral roadmap of the project encompasses the integration of **computational pathology foundation models** (UNI, Virchow2, CONCH, PathOrchestra, TITAN), advanced segmentation techniques with **SAM 2**, automatic generation of clinical conclusions with **multimodal language models**, and multicentric clinical validation with publication in indexed scientific journals.

---

## 🏥 Motivación Clínica

El **cáncer gástrico** representa la **5ª neoplasia maligna más frecuente** a nivel mundial y la **3ª causa de mortalidad por cáncer**, con especial incidencia en países de América Latina, Asia Oriental y Europa del Este. La detección precoz de sus lesiones precursoras es fundamental para reducir la mortalidad.

La **Cascada de Correa** describe la secuencia de eventos histopatológicos que conducen al adenocarcinoma gástrico de tipo intestinal:

```
Mucosa Normal
     ↓
Gastritis Crónica (H. pylori)
     ↓
Gastritis Crónica Atrófica
     ↓
Metaplasia Intestinal  ◄─── PUNTO CRÍTICO DE INTERVENCIÓN
     ↓
Displasia de Bajo Grado
     ↓
Displasia de Alto Grado
     ↓
Adenocarcinoma Gástrico
```

La **metaplasia intestinal gástrica (MIG)** constituye el punto de inflexión clínico más relevante en esta cascada, ya que su detección temprana permite implementar estrategias de vigilancia endoscópica que pueden prevenir la progresión maligna. Sin embargo, su diagnóstico histopatológico manual es:

- ⏱️ **Lento**: requiere entre 15 y 45 minutos por caso según la complejidad
- 👁️ **Subjetivo**: con variabilidad interobservador significativa (κ < 0.7 en algunos estudios)
- 🏥 **Limitado**: en contextos de recursos humanos reducidos, frecuentes en Latinoamérica

Esta plataforma surge como respuesta a estas limitaciones, aportando herramientas de inteligencia artificial para **aumentar la eficiencia diagnóstica**, **reducir la variabilidad** y **democratizar el acceso** a diagnóstico anatomopatológico de calidad.

---

## 📌 Estado Actual del Proyecto (v1.0)

### ✅ Funcionalidades Implementadas

| Módulo | Descripción | Estado |
|---|---|---|
| 🗃️ Gestión de Pacientes | Registro de nombre, apellidos, DNI, edad, género, ciudad, doctor, entidad, muestra, historia, procedencia, fecha de obtención | ✅ Funcional |
| 🔍 Detección con YOLOv8 | Inferencia con modelo `Best Model definitivo.pt` personalizado; configurable por umbral de confianza | ✅ Funcional |
| 📋 Sistema Sydney Actualizado | Clasificación manual de Localización, Inflamación Crónica, Actividad, Displasia, Metaplasia Intestinal, Atrofia, *H. pylori* | ✅ Funcional |
| 📄 Reporte PDF Clínico | Generación de informe anatomopatológico con `fpdf2`, integra imagen anotada y datos del Sistema Sydney | ✅ Funcional |
| 🖥️ Interfaz Streamlit | Aplicación web multipage con versión en español (`main.py`) e inglés (`ini.py`) | ✅ Funcional |
| 🗂️ Placeholder Biopsia de Mama | Módulo reservado para futuro protocolo de biopsia mamaria | 🚧 Placeholder |

### ⚙️ Flujo Actual del Sistema

```
Usuario (Patólogo)
       │
       ▼
┌─────────────────────────────────────────────┐
│              Interfaz Streamlit              │
│                  (main.py)                  │
└──────────────┬──────────────────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
┌──────────────┐  ┌─────────────────────────────┐
│  Datos del   │  │      Biopsia Gástrica        │
│  Paciente    │  │       (gastric.py)           │
│  (pagina_    │  └──────────────┬──────────────┘
│  principal)  │                 │
└──────────────┘        ┌────────┴────────┐
                        ▼                 ▼
               ┌──────────────┐  ┌──────────────┐
               │  Macroscopia │  │  Microscopia │
               │  (imágenes)  │  │ (Sydney Sys) │
               └──────┬───────┘  └──────┬───────┘
                      │                  │
                      ▼                  │
             ┌────────────────┐          │
             │  inference.py  │          │
             │  YOLOv8 Model  │          │
             │  (.pt weights) │          │
             └────────┬───────┘          │
                      │                  │
                      └────────┬─────────┘
                               ▼
                      ┌─────────────────┐
                      │    pdInf.py     │
                      │  Reporte PDF    │
                      │   (fpdf2)       │
                      └─────────────────┘
```

---

## 🗺️ Hoja de Ruta Doctoral (Roadmap)

> Este roadmap representa el plan de investigación y desarrollo doctoral del proyecto, estructurado en 6 fases progresivas hacia una plataforma de patología computacional de clase mundial.

---

### 🔷 Fase 1 — Integración de Modelos Fundacionales de Patología

> **Objetivo**: Reemplazar o complementar el YOLOv8 actual con modelos fundacionales entrenados en cientos de millones de imágenes histopatológicas, obteniendo representaciones más ricas y transferibles.

Los **modelos fundacionales de patología computacional** (Pathology Foundation Models, PFMs) son redes neuronales profundas preentrenadas con vastas colecciones de imágenes histológicas mediante aprendizaje auto-supervisado, que sirven como extractores de características universales para una amplia gama de tareas diagnósticas.

#### Modelos a integrar y evaluar:

| Modelo | Organización | Parámetros | Publicación | HuggingFace |
|---|---|---|---|---|
| **UNI** | MahmoodLab (Harvard) | ViT-Large | *Nature Medicine* 2024 | `MahmoodLab/UNI` |
| **Virchow2** | Paige AI | 631.2M (ViT-H) | *Nature Medicine* 2024 | `paige-ai/Virchow2` |
| **CONCH** | MahmoodLab (Harvard) | Vision-Language | *Nature Medicine* 2024 | `MahmoodLab/CONCH` |
| **PathOrchestra** | AI4Pathology | Multi-task | *arXiv* 2024 | `AI4Pathology/PathOrchestra` |
| **H-Optimus-1** | Bioptimus | ViT-g (1.1B) | 2024 | `bioptimus/H-optimus-1` |
| **Phikon-v2** | Owkin | ViT-Large | *ECDP* 2024 | `owkin/phikon-v2` |
| **TITAN** | MahmoodLab (Harvard) | Multimodal | *Nature* 2025 | `MahmoodLab/TITAN` |
| **CTransPath** | Tencent AI Lab | Swin-T modificado | *Medical Image Analysis* 2022 | `jamesdolezal/CTransPath` |
| **PLIP** | Stanford | CLIP-based | *Nature Medicine* 2023 | `vinid/plip` |
| **CHIEF** | BWH/HMS | CTransPath+CLIP | *Nature* 2024 | `tumor-microenvironment/CHIEF` |

#### Plan de trabajo Fase 1:

- [ ] Configurar entorno con acceso a HuggingFace Hub (`huggingface_hub`)
- [ ] Implementar pipeline de extracción de parches (*patch extraction*) desde imágenes de biopsia a 20×/40×
- [ ] Extraer embeddings con cada PFM para el dataset de metaplasia intestinal
- [ ] Entrenar clasificadores *linear probe* sobre los embeddings (scikit-learn, PyTorch)
- [ ] Benchmark comparativo: PFMs vs. YOLOv8 actual
- [ ] Métricas de evaluación: AUC-ROC, F1, Accuracy, Sensitivity, Specificity, mAP

---

### 🔷 Fase 2 — Segmentación Avanzada

> **Objetivo**: Migrar de detección por bounding boxes a segmentación semántica e instanciada a nivel de píxel, permitiendo cuantificación morfológica precisa de las lesiones.

#### Componentes:

**SAM 2 (Segment Anything Model 2)** — Meta AI 2024
- Segmentación interactiva guiada por puntos, cajas o máscaras
- Aplicación: segmentación interactiva de focos de metaplasia por el patólogo
- Repositorio: [facebookresearch/sam2](https://github.com/facebookresearch/sam2)

**YOLOv11-seg (Ultralytics)**
- Segmentación por instancias en tiempo real
- Extensión natural del modelo YOLOv8 actual
- Permite segmentar cada foco de metaplasia individualmente

**MedSAM (Medical SAM)**
- Adaptación de SAM para imágenes médicas
- Fine-tuning específico en histopatología

#### Plan de trabajo Fase 2:

- [ ] Generar máscaras de segmentación a partir de anotaciones existentes (CVAT, LabelMe)
- [ ] Convertir dataset de detección (bounding boxes) a dataset de segmentación
- [ ] Fine-tuning de YOLOv11-seg para segmentación de metaplasia
- [ ] Integrar SAM 2 como herramienta de corrección interactiva en la interfaz
- [ ] Calcular métricas morfológicas: área relativa de metaplasia, distribución espacial

---

### 🔷 Fase 3 — Clasificación Automática Asistida por IA

> **Objetivo**: Automatizar el llenado del Sistema Sydney Actualizado utilizando embeddings de modelos fundacionales y clasificadores entrenados por expertos.

#### Componentes:

**Pre-llenado del Sistema Sydney**
- Clasificación automática de: tipo de metaplasia (completa/incompleta), grado de inflamación crónica, actividad neutrofílica, grado de atrofia, presencia de displasia, detección de *H. pylori*
- Basado en embeddings de PFMs + clasificadores supervisados o zero-shot (CONCH, TITAN)

**Explainability / XAI**
- **Grad-CAM**: mapas de activación de clase para CNNs
- **Attention Maps**: visualización de atención en ViT
- **SHAP**: valores de Shapley para clasificadores sobre embeddings
- Objetivo: justificar decisiones de la IA ante el clínico (requisito ético-regulatorio)

#### Plan de trabajo Fase 3:

- [ ] Anotar dataset con etiquetas del Sistema Sydney (colaboración con patólogos expertos)
- [ ] Entrenar clasificadores por categoría Sydney sobre embeddings de PFMs
- [ ] Evaluar zero-shot con CONCH y TITAN usando prompts clínicos en español
- [ ] Implementar Grad-CAM y Attention Maps sobre el modelo de detección
- [ ] Integrar visualizaciones XAI en la interfaz Streamlit

---

### 🔷 Fase 4 — Generación Automática de Reportes con LLMs

> **Objetivo**: Automatizar la redacción de conclusiones clínicas histopatológicas utilizando modelos de lenguaje multimodales, siguiendo estándares internacionales de reporte anatomopatológico.

#### Modelos a integrar:

| Modelo | Tipo | Aplicación |
|---|---|---|
| **CONCH** | Vision-Language (patología) | Descripción histológica automática |
| **LLaVA-Med** | Multimodal médico | Generación de texto clínico |
| **BioViL-T** | Biomédico temporal | Análisis longitudinal |
| **GPT-4V / Claude 3** | General multimodal | Síntesis de conclusiones |
| **Llama 3 / Mistral** | LLM open-source | Generación local (privacidad) |

#### Estándar de reporte objetivo:

- **CAP (College of American Pathologists)** — *Cancer Protocols* para adenocarcinoma gástrico
- **OLGA/OLGIM** — Staging de metaplasia intestinal y gastritis atrófica

#### Plan de trabajo Fase 4:

- [ ] Diseñar prompt engineering para conclusiones clínicas en español
- [ ] Integrar API de modelos multimodales (CONCH, LLaVA-Med)
- [ ] Desarrollar templates de reporte según protocolo CAP
- [ ] Implementar sistema de revisión/edición de conclusiones por el patólogo
- [ ] Evaluación de calidad: BLEU, ROUGE, evaluación experta ciega

---

### 🔷 Fase 5 — Infraestructura y Calidad de Software

> **Objetivo**: Transformar el prototipo en una aplicación clínica robusta, segura, escalable y mantenible, apta para entornos hospitalarios reales.

#### Componentes:

**Base de datos**
- [ ] SQLite → PostgreSQL para persistencia de datos
- [ ] ORM con SQLAlchemy
- [ ] Migración de esquemas con Alembic
- [ ] Backup automático y auditoría de cambios

**Seguridad y Privacidad**
- [ ] Autenticación de usuarios (JWT / OAuth2)
- [ ] Control de acceso basado en roles (RBAC): patólogo, médico referente, administrador
- [ ] Cifrado de datos sensibles (AES-256)
- [ ] Cumplimiento HIPAA / GDPR / normativa MINSA (Perú)
- [ ] Anonimización de imágenes para uso en investigación

**DevOps**
- [ ] CI/CD con GitHub Actions (lint → test → build → deploy)
- [ ] Containerización con Docker y Docker Compose
- [ ] Configuración de entorno con `.env` y secretos de GitHub
- [ ] Despliegue en Streamlit Community Cloud / AWS / Azure

**Calidad de Código**
- [ ] Tests unitarios e integración con `pytest`
- [ ] Cobertura de código ≥ 80% (`coverage.py`)
- [ ] Pre-commit hooks: `black` (formatter), `ruff` (linter), `mypy` (type checking)
- [ ] Documentación de API con `mkdocs` o `Sphinx`

---

### 🔷 Fase 6 — Validación Clínica y Publicación Científica

> **Objetivo**: Demostrar la eficacia clínica de la plataforma mediante estudios rigurosos y difundir los resultados en revistas científicas de alto impacto.

#### Dataset y Anotaciones

- [ ] Construir dataset propio de metaplasia intestinal anotado por ≥ 2 patólogos expertos
- [ ] Protocolo de anotación: acuerdo inter-anotador (κ de Cohen ≥ 0.8)
- [ ] Gestión del dataset con DVC (*Data Version Control*)
- [ ] Depósito en repositorio público (Zenodo, TCIA, Grand Challenge)

#### Métricas de Evaluación Clínica

| Métrica | Descripción | Umbral mínimo |
|---|---|---|
| **Sensibilidad** | Detección de casos positivos | ≥ 90% |
| **Especificidad** | Exclusión de falsos positivos | ≥ 85% |
| **AUC-ROC** | Rendimiento global del clasificador | ≥ 0.92 |
| **F1-Score** | Balance precisión-sensibilidad | ≥ 0.88 |
| **mAP@0.5** | Precisión media de detección | ≥ 0.75 |
| **Acuerdo inter-observador** | IA vs. Patólogo experto (κ) | ≥ 0.80 |

#### Validación Multicéntrica

- [ ] Colaboración con hospitales de Perú, Colombia, México, Argentina
- [ ] Protocolo IRB / CIEI institucional
- [ ] Validación externa en dataset no visto durante entrenamiento

#### Publicación Objetivo

| Revista / Venue | Factor de Impacto | Tipo |
|---|---|---|
| *Nature Digital Medicine* | IF > 15 | Journal |
| *Medical Image Analysis* | IF > 10 | Journal |
| *Gut* | IF > 20 | Journal (gastroenterología) |
| *arXiv cs.CV / q-bio* | — | Preprint |
| *MICCAI* | A* | Conferencia |
| *PathAI Symposium* | — | Conferencia especializada |

---

## 🏗️ Arquitectura Propuesta (v2.0)

```
Usuario (Patólogo)
       │
       ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Interfaz Streamlit v2.0                        │
│         (Autenticación · RBAC · Multi-hospital · ES/EN)          │
└────────────────────────────┬─────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐
│  Datos del   │  │ Biopsia Gástrica│  │  Otros Protocolos│
│  Paciente    │  │  (gastric.py)   │  │  (Mama, Colon…)  │
│  (PostgreSQL)│  └────────┬────────┘  └──────────────────┘
└──────────────┘           │
                  ┌─────────┴──────────┐
                  ▼                    ▼
         ┌──────────────┐    ┌──────────────────┐
         │  Macroscopia │    │   Microscopia    │
         │   + SAM 2    │    │  Sistema Sydney  │
         │ (segmenta-   │    │  (Auto-llenado   │
         │   ción)      │    │   con PFMs)      │
         └──────┬───────┘    └──────┬───────────┘
                │                   │
                ▼                   ▼
       ┌─────────────────────────────────────┐
       │     Pipeline de Modelos de IA       │
       │                                     │
       │  ┌─────────┐  ┌──────────────────┐  │
       │  │ YOLOv8  │  │  Foundation      │  │
       │  │ /v11-seg│  │  Models          │  │
       │  │(detect/ │  │  UNI · Virchow2  │  │
       │  │ segment)│  │  CONCH · TITAN   │  │
       │  └─────────┘  │  PathOrchestra   │  │
       │               └──────────────────┘  │
       │  ┌──────────────────────────────┐   │
       │  │  XAI: Grad-CAM · Attn Maps  │   │
       │  └──────────────────────────────┘   │
       └──────────────────┬──────────────────┘
                          │
                          ▼
             ┌────────────────────────┐
             │   Generación de        │
             │   Reportes con LLMs    │
             │   CONCH · LLaVA-Med   │
             │   Estándar CAP/OLGIM  │
             └────────────┬───────────┘
                          │
                          ▼
             ┌────────────────────────┐
             │    Base de Datos       │
             │    PostgreSQL + ORM    │
             │    + Auditoría         │
             └────────────────────────┘
```

---

## 📚 Modelos Fundacionales de Referencia

| Modelo | Hub / Repositorio | Paper | Parámetros | Descripción |
|---|---|---|---|---|
| **UNI** | `MahmoodLab/UNI` | *Nature Medicine* 2024 | ViT-L (307M) | FM de patología universal; preentrenado con >100M parches histológicos de 20 tipos de tejido |
| **Virchow2** | `paige-ai/Virchow2` | *Nature Medicine* 2024 | ViT-H (631M) | Preentrenado en 3.1M WSIs de Paige; estado del arte en múltiples benchmarks |
| **CONCH** | `MahmoodLab/CONCH` | *Nature Medicine* 2024 | Vision-Language | Modelo visión-lenguaje para patología; zero-shot, VQA, descripción histológica |
| **TITAN** | `MahmoodLab/TITAN` | *Nature* 2025 | Multimodal | Clasificación zero-shot de WSIs completos; combina imagen + texto clínico |
| **PathOrchestra** | `AI4Pathology/PathOrchestra` | *arXiv* 2024 | Multi-task | Entrena ≥100 tareas clínicas simultáneamente; alta versatilidad |
| **H-Optimus-1** | `bioptimus/H-optimus-1` | 2024 | ViT-g (1.1B) | Mayor modelo de patología open-source; superior en benchmarks de recuperación |
| **Phikon-v2** | `owkin/phikon-v2` | *ECDP* 2024 | ViT-L | Preentrenado con DINOv2; optimizado para patología oncológica europea |
| **CHIEF** | `tumor-microenvironment/CHIEF` | *Nature* 2024 | CTransPath+CLIP | Combina características visuales y contexto clínico textual |
| **PLIP** | `vinid/plip` | *Nature Medicine* 2023 | CLIP-based | Par imagen-texto de Twitter PathCap; fuerte en búsqueda semántica |
| **CTransPath** | Community | *Med. Image Anal.* 2022 | Swin-T (28M) | Transformador jerárquico con atención contextual para histología |
| **GigaPath** | `prov-gigapath` | *Nature* 2024 | ViT-g (1.1B) | Preentrenado en 1.3B parches de Providence Health; modelado WSI completo |
| **SAM 2** | `facebook/sam2` | *arXiv* 2024 | ViT-B/L/H | Segmentación interactiva universal; adaptable a patología con prompts |
| **MedSAM** | Community | *Nature Comm.* 2024 | ViT-B | SAM adaptado para imágenes médicas; incluye histopatología |

---

## 🛠️ Stack Tecnológico

### Actual (v1.0)

| Categoría | Tecnología | Versión | Rol |
|---|---|---|---|
| **Interfaz** | Streamlit | 1.29 | Aplicación web clínica |
| **Deep Learning** | PyTorch | 2.1.2 | Backend de inferencia |
| **Detección** | Ultralytics YOLOv8 | 8.0.231 | Detección de metaplasia |
| **Visión** | OpenCV | 4.8.1 | Preprocesamiento de imágenes |
| **Reporte** | fpdf2 | 2.7.7 | Generación de PDF clínico |
| **Datos** | pandas | 2.1.4 | Manipulación de datos |
| **Visualización** | matplotlib / seaborn | 3.8.2 | Gráficos de resultados |

### Planificado (v2.0)

| Categoría | Tecnología | Rol |
|---|---|---|
| **Foundation Models** | UNI, Virchow2, CONCH, TITAN | Extracción de features histológicas |
| **Segmentación** | SAM 2, YOLOv11-seg | Segmentación a nivel de píxel |
| **LLMs** | CONCH, LLaVA-Med, Llama 3 | Generación automática de reportes |
| **Base de datos** | PostgreSQL + SQLAlchemy | Persistencia robusta de datos |
| **ORM / Migraciones** | SQLAlchemy + Alembic | Gestión del esquema de datos |
| **XAI** | Grad-CAM, captum | Explicabilidad de modelos |
| **Autenticación** | JWT / OAuth2 | Seguridad clínica |
| **CI/CD** | GitHub Actions | Integración y despliegue continuo |
| **Contenedor** | Docker + Docker Compose | Portabilidad y reproducibilidad |
| **Tests** | pytest + coverage | Calidad del código |
| **Linting** | black + ruff + mypy | Calidad y estilo de código |
| **Datos** | DVC | Versionado de datasets y modelos |
| **Documentación** | MkDocs + Material | Documentación del proyecto |

---

## 📁 Estructura Propuesta del Repositorio (v2.0)

```
Gestion-de-Metaplasias/
├── 📄 README.md
├── 📄 LICENSE
├── 📄 .gitignore
├── 📄 .env.example
├── 📄 requirements.txt          # Dependencias de producción
├── 📄 requirements-dev.txt      # Dependencias de desarrollo
├── 📄 pyproject.toml            # Configuración black, ruff, mypy
├── 📄 docker-compose.yml
├── 📄 Dockerfile
│
├── 📁 app/                      # Código fuente principal
│   ├── main.py                  # Punto de entrada Streamlit
│   ├── config.py                # Configuración centralizada
│   ├── auth/                    # Autenticación y RBAC
│   ├── patients/                # Módulo de gestión de pacientes
│   ├── protocols/
│   │   ├── gastric/             # Protocolo biopsia gástrica
│   │   ├── breast/              # Protocolo biopsia de mama
│   │   └── colon/               # Futuro: biopsia de colon
│   └── reports/                 # Generación de reportes PDF
│
├── 📁 ai/                       # Módulos de Inteligencia Artificial
│   ├── detection/               # Detección con YOLOv8/v11
│   ├── segmentation/            # Segmentación con SAM 2
│   ├── foundation/              # Extractores de features (PFMs)
│   │   ├── uni.py
│   │   ├── virchow2.py
│   │   ├── conch.py
│   │   └── titan.py
│   ├── classification/          # Clasificación Sistema Sydney
│   ├── xai/                     # Explicabilidad (Grad-CAM, Attn)
│   └── llm/                     # Generación automática de reportes
│
├── 📁 database/                 # Capa de persistencia
│   ├── models.py                # Modelos ORM SQLAlchemy
│   ├── crud.py                  # Operaciones CRUD
│   └── migrations/              # Alembic migrations
│
├── 📁 models/                   # Pesos de modelos entrenados
│   └── yolov8_metaplasia.pt
│
├── 📁 data/
│   ├── testimages/              # Imágenes de prueba
│   ├── imgs/                    # Recursos estáticos (templates PDF)
│   └── .dvc/                    # DVC tracking
│
├── 📁 tests/                    # Suite de tests
│   ├── unit/
│   ├── integration/
│   └── conftest.py
│
├── 📁 docs/                     # Documentación técnica
│   ├── index.md
│   ├── architecture.md
│   └── clinical_validation.md
│
└── 📁 notebooks/                # Jupyter Notebooks de investigación
    ├── 01_eda.ipynb
    ├── 02_model_benchmarks.ipynb
    └── 03_clinical_validation.ipynb
```

---

## ⚙️ Instalación y Uso

### Requisitos

- Python 3.10+
- CUDA 11.8+ (recomendado para GPU) o CPU
- 8 GB RAM mínimo (16 GB recomendado)

### Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/BryPhysic/Gestion-de-Metaplasias.git
cd Gestion-de-Metaplasias

# 2. Crear entorno virtual
python -m venv venv
source venv/bin/activate      # Linux / macOS
# venv\Scripts\activate       # Windows

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Ejecutar la aplicación (versión español)
streamlit run main.py

# 5. Ejecutar la aplicación (versión inglés)
streamlit run ini.py
```

### Uso Básico

1. **Ingrese los datos del paciente** en la sección "Datos del Paciente" y presione "Guardar Datos del Paciente".
2. Navegue a **"Biopsia Gástrica"** en el menú lateral.
3. Suba la imagen histológica (`.jpg`, `.png`, `.tiff`).
4. Ajuste el **umbral de confianza** del modelo YOLOv8.
5. Ejecute la detección y revise los bounding boxes sobre las áreas de metaplasia.
6. Complete el formulario del **Sistema Sydney Actualizado**.
7. Genere el **Reporte PDF** clínico.

---

## 🤝 Cómo Contribuir

¡Las contribuciones son bienvenidas! Por favor, siga las siguientes pautas:

### Proceso de contribución

1. **Fork** el repositorio
2. Cree una rama para su feature: `git checkout -b feature/nombre-del-feature`
3. Realice sus cambios siguiendo las convenciones del proyecto
4. Asegúrese de que el código pasa los tests: `pytest tests/`
5. Formatee el código: `black . && ruff check .`
6. Haga commit con un mensaje descriptivo: `git commit -m "feat: descripción del cambio"`
7. Haga push a su rama: `git push origin feature/nombre-del-feature`
8. Abra un **Pull Request** describiendo sus cambios

### Convenciones

- **Estilo de código**: [PEP 8](https://peps.python.org/pep-0008/) + Black formatter
- **Tipo de commits**: [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/)
- **Idioma del código**: Inglés para variables, funciones y comentarios técnicos
- **Idioma de la UI**: Español para la interfaz de usuario
- **Tests**: Añadir tests para cada nueva función o módulo
- **Documentación**: Actualizar docstrings y README si es necesario

### Áreas de contribución prioritarias

- 🤖 Integración de modelos fundacionales de patología
- 🧪 Escritura de tests unitarios e integración
- 🌐 Traducción y localización
- 📊 Nuevos protocolos de biopsia
- 🐛 Reporte y corrección de bugs

### Código de Conducta

Este proyecto se adhiere al [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/es/version/2/1/code_of_conduct/). Al participar, se espera que respete este código.

---

## 📖 Referencias

### Papers Fundacionales del Proyecto

1. **Chen, R. J. et al.** (2024). A general-purpose AI system for pathology. *Nature Medicine*, 30, 850–862. [UNI] https://doi.org/10.1038/s41591-024-02857-3

2. **Virchow, E. et al.** (2024). Virchow2: Scaling Self-Supervised Mixed Magnification Models in Pathology. *Nature Medicine*. [Virchow2] https://arxiv.org/abs/2408.00738

3. **Lu, M. Y. et al.** (2024). A visual-language foundation model for computational pathology. *Nature Medicine*, 30, 863–874. [CONCH] https://doi.org/10.1038/s41591-024-02856-4

4. **Ding, L. et al.** (2024). PathOrchestra: a versatile clinical-grade pathology foundation model through heterogeneous data curation and model scaling. *arXiv*. https://arxiv.org/abs/2412.18027

5. **Shaikovski, G. et al.** (2024). TITAN: A foundation model for clinical-grade multi-stain, multi-modality pathology. *Nature*. [TITAN] https://arxiv.org/abs/2411.19666

6. **Filiot, A. et al.** (2024). Phikon-v2: A Large and Public Feature Extractor for Histopathology Using Universal SSL. *ECDP 2024*. [Phikon-v2] https://arxiv.org/abs/2409.09173

7. **Wang, X. et al.** (2024). A pathology foundation model for cancer diagnosis and prognosis prediction. *Nature*, 634, 970–978. [CHIEF] https://doi.org/10.1038/s41586-024-07894-z

8. **Xu, H. et al.** (2024). A whole-slide foundation model for digital pathology from real-world data. *Nature*, 630, 181–188. [GigaPath] https://doi.org/10.1038/s41586-024-07441-w

9. **Ravi, N. et al.** (2024). SAM 2: Segment Anything in Images and Videos. *arXiv*. https://arxiv.org/abs/2408.00714

### Contexto Clínico

10. **Correa, P.** (1992). Human gastric carcinogenesis: a multistep and multifactorial process. *Cancer Research*, 52(24), 6735–6740.

11. **Dixon, M. F. et al.** (1996). Classification and grading of gastritis: the updated Sydney System. *The American Journal of Surgical Pathology*, 20(10), 1161–1181.

12. **Rugge, M. et al.** (2007). Gastritis OLGA-staging & gastric cancer risk: a twelve-year clinico-pathological follow-up study. *Alimentary Pharmacology & Therapeutics*, 25(10), 1109–1114.

13. **Sung, H. et al.** (2021). Global Cancer Statistics 2020: GLOBOCAN estimates of incidence and mortality worldwide for 36 cancers in 185 countries. *CA: A Cancer Journal for Clinicians*, 71(3), 209–249.

14. **Redmon, J. et al.** (2016). You Only Look Once: Unified, Real-Time Object Detection. *CVPR 2016*. https://arxiv.org/abs/1506.02640

15. **Jocher, G. et al.** (2023). Ultralytics YOLOv8. https://github.com/ultralytics/ultralytics

---

## 📜 Licencia

Este proyecto está bajo la licencia **MIT**. Consulte el archivo [LICENSE](LICENSE) para más detalles.

---

## 👤 Contacto / Autores

**Proyecto desarrollado en el marco de investigación doctoral en Patología Computacional**

| Rol | Contacto |
|---|---|
| 🔬 Investigador Principal | [@BryPhysic](https://github.com/BryPhysic) |
| 🏥 Institución | Universidad / Hospital (Latinoamérica) |
| 📧 Email | Disponible en perfil de GitHub |

---

<div align="center">

**⭐ Si este proyecto es útil para su investigación, considere dejar una estrella en GitHub ⭐**

*Construyendo el futuro de la patología computacional en Latinoamérica* 🌎

[![GitHub stars](https://img.shields.io/github/stars/BryPhysic/Gestion-de-Metaplasias?style=social)](https://github.com/BryPhysic/Gestion-de-Metaplasias/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/BryPhysic/Gestion-de-Metaplasias?style=social)](https://github.com/BryPhysic/Gestion-de-Metaplasias/network/members)

</div>
