# Giocrisrai Godoy Bonillo

[English](README.md) · **Español**

**AI Engineer** · Agentes LLM y RAG en producción · Entrega de cara al cliente (forward-deployed) · Seguridad de LLM · Puerto Montt, Chile

Ingeniería de IA para **sistemas en producción** — no prototipos, no demos.
Verificación y seguridad de agentes LLM, visión por computador para robótica, y modelos predictivos para industrias reguladas.

[![Portfolio](https://img.shields.io/badge/Portfolio-giocrisrai.com-0a6a79?style=flat-square)](https://giocrisrai.com/es/)
[![CV](https://img.shields.io/badge/Descargar%20CV-PDF-f59e0b?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://giocrisrai.com/cv/Giocrisrai_Godoy_AI_Engineer_CV_ES.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Giocrisrai-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/giocrisrai)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Giocrisrai-FF6C00?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/giocrisrai)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--9749--3918-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-9749-3918)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=koPbchMAAAAJ)
[![Email](https://img.shields.io/badge/Email-contact@giocrisrai.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:contact@giocrisrai.com)

---

Ingeniero de IA con formación en Mecatrónica, Magíster en Inteligencia Artificial y Magíster en Ingeniería Matemática y Computación (tesis defendida en 2026, resta una asignatura). Construyo y **opero** sistemas de IA en producción: una plataforma de evaluación con LLM que corre en Azure, desarrollada como investigación aplicada con Duoc UC, auditorías de seguridad de agentes conversacionales para empresas chilenas, robótica autónoma en el borde (Jetson + TensorRT) y estimación de pose 6-DoF con Transformers. Hoy soy profesor e investigador en Duoc UC e ingeniero de datos en MTsolutions (IIoT para manufactura).

La diferencia que me importa: **no solo pruebo sistemas de IA, los mantengo corriendo con usuarios e incidentes reales.**

Disponible para cargos de Senior AI Engineer, Forward Deployed Engineer y seguridad de IA, y para consultorías. Español e inglés.

---

## En qué trabajo

| | |
|---|---|
| **AI Assurance & Seguridad de LLM** | Auditoría de agentes conversacionales mapeada a OWASP Top 10 for LLM Applications y NIST AI RMF: prompt injection, fuga de system prompt, agencia excesiva, consumo no acotado. → [`agent-assurance`](https://github.com/Giocrisrai/agent-assurance) |
| **IA generativa en producción** | Plataforma de corrección con IA y human-in-the-loop, desarrollada con Duoc UC sobre Azure. Triage clínico conversacional (web + WhatsApp). Video generativo con Veo 3.1. |
| **Computer Vision & Robótica** | Estimación de pose 6-DoF con Transformers (FoundationPose) y Diffusion Models sobre benchmarks BOP. Duckiebot autónomo: YOLO26 → TensorRT en Jetson Nano (mAP50 0.937). |
| **IA para industrias reguladas** | Alerta temprana de temperatura y oxígeno del mar para centros de salmón, con un pronóstico público diario: [`Fjordwatch`](https://giocrisrai.github.io/aquaculture-environmental-forecasting/). Mantenimiento predictivo industrial. |
| **Desarrollo con agentes de IA** | Trabajo a diario con agentes de programación (Claude Code CLI, subagentes, herramientas MCP), respaldado por tests automatizados y revisión de código. También enseño a usarlos: [`taller-ia-agentes-biblioteca`](https://github.com/Giocrisrai/taller-ia-agentes-biblioteca). |
| **Data Engineering & MLOps** | Kedro, Airflow, Docker, FastAPI, CI/CD, observabilidad. Sistemas reproducibles de prototipo a producción. |

---

## Proyectos destacados

<table>
<tr>
<td width="33%" valign="top">
<a href="https://giocrisrai.github.io/agent-assurance/"><img src="assets/agent-assurance.webp" alt="Informe de seguridad de ejemplo con hallazgos por severidad" width="100%"></a>
<b>agent-assurance</b><br>
<sub>Pruebas de seguridad para agentes LLM, según el OWASP LLM Top 10<br><a href="https://giocrisrai.github.io/agent-assurance/"><b>Demo en vivo</b></a> · <a href="https://github.com/Giocrisrai/agent-assurance">Código</a></sub>
</td>
<td width="33%" valign="top">
<a href="https://giocrisrai.github.io/pose6dof-transformers-diffusion/"><img src="assets/pose6dof.webp" alt="Panel de resultados de la tesis" width="100%"></a>
<b>Estimación de pose 6-DoF</b><br>
<sub>Transformers y modelos de difusión para bin picking robótico<br><a href="https://giocrisrai.github.io/pose6dof-transformers-diffusion/"><b>Demo en vivo</b></a> · <a href="https://github.com/Giocrisrai/pose6dof-transformers-diffusion">Código</a></sub>
</td>
<td width="33%" valign="top">
<a href="https://giocrisrai.github.io/teaching_assistant_in_code_review/"><img src="assets/code-reviewer.webp" alt="Informe de evaluación de ejemplo con puntaje y nota" width="100%"></a>
<b>AI Code Reviewer</b><br>
<sub>Corrección de código con rúbrica usando Gemini<br><a href="https://giocrisrai.github.io/teaching_assistant_in_code_review/"><b>Demo en vivo</b></a> · <a href="https://github.com/Giocrisrai/teaching_assistant_in_code_review">Código</a></sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://giocrisrai.github.io/chatpdfgio/"><img src="assets/chatpdfgio.webp" alt="Demo de recuperación: una pregunta y sus pasajes ordenados" width="100%"></a>
<b>ChatPDFGio</b><br>
<sub>RAG full-stack que responde citando sus fuentes<br><a href="https://giocrisrai.github.io/chatpdfgio/"><b>Demo en vivo</b></a> · <a href="https://github.com/Giocrisrai/chatpdfgio">Código</a></sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Giocrisrai/duckietown-db21j4-autonomy"><img src="assets/duckietown.webp" alt="Cuadro del simulador: seguimiento de carril y línea de detención" width="100%"></a>
<b>Duckietown DB21-J4</b><br>
<sub>YOLO26 con TensorRT en una Jetson Nano, 404 pruebas<br><a href="https://huggingface.co/spaces/giocrisrai/duckiebot-detector"><b>Demo en vivo</b></a> · <a href="https://github.com/Giocrisrai/duckietown-db21j4-autonomy">Código</a></sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Giocrisrai/guitar-practice-trainer"><img src="assets/guitar.webp" alt="Pantalla de práctica con el carril de notas" width="100%"></a>
<b>guitar-practice-trainer</b><br>
<sub>Detección de tono en tiempo real para practicar guitarra<br><a href="https://github.com/Giocrisrai/guitar-practice-trainer">Código</a></sub>
</td>
</tr>
<tr>
<td colspan="3" valign="top">
<a href="https://giocrisrai.github.io/aquaculture-environmental-forecasting/"><img src="assets/fjordwatch.webp" alt="Ilustración de una jaula de salmones en un fiordo" width="100%"></a>
<b>Fjordwatch</b><br>
<sub>Pronóstico a siete días de la temperatura del mar para centros de salmón del sur de Chile, y el oxígeno que necesitarán los peces<br><a href="https://giocrisrai.github.io/aquaculture-environmental-forecasting/"><b>Panel en vivo</b></a> · <a href="https://giocrisrai.github.io/aquaculture-environmental-forecasting/explainer.mp4">Video</a> · <a href="https://github.com/Giocrisrai/aquaculture-environmental-forecasting">Código</a></sub>
</td>
</tr>
</table>

### [agent-assurance](https://github.com/Giocrisrai/agent-assurance) — Seguridad de agentes LLM
Metodología y arnés de pruebas para evaluar la seguridad de agentes y aplicaciones LLM en producción, destilado de auditorías reales. Mapeado a OWASP LLM Top 10. 5 sondas, CLI, informe listo para cliente, CI en Python 3.11–3.13, en PyPI como [`llm-agent-assurance`](https://pypi.org/project/llm-agent-assurance/) · [DOI](https://doi.org/10.5281/zenodo.24698791). **[Ver un informe de ejemplo →](https://giocrisrai.github.io/agent-assurance/)**

`OWASP LLM` `Red Teaming` `Prompt Injection` `Python` `Security`

### [pose6dof-transformers-diffusion](https://github.com/Giocrisrai/pose6dof-transformers-diffusion) — Estimación de Pose 6-DoF
Tesis de Máster (UNIR 2026). Pipeline end-to-end: FoundationPose (Transformers, CVPR 2024) vs GDR-Net++ en benchmarks BOP, con una Diffusion Policy que genera trayectorias de agarre. Después de la tesis, en simulación: un muestreador destilado a un paso (3,9 ms de mediana en un M1) y el pick-and-place con apariencia aleatoria de 36 % a 92 % (sin distractores). 300+ tests, bootstrap CI 95%, paquete publicado en PyPI ([`bop-bootstrap-ci`](https://pypi.org/project/bop-bootstrap-ci/)) · [DOI](https://doi.org/10.5281/zenodo.24719056). **[Dashboard de resultados en vivo →](https://giocrisrai.github.io/pose6dof-transformers-diffusion/)**

`Transformers` `Diffusion Models` `PyTorch` `SE(3) Lie Groups` `BOP Benchmark` `ROS 2`

### [Fjordwatch](https://github.com/Giocrisrai/aquaculture-environmental-forecasting) — Alerta temprana para centros de salmón
Pronóstico a siete días de la temperatura del mar en cinco zonas de cultivo del sur de Chile, y el oxígeno que necesitará el salmón. Una tarea diaria compara modelos estadísticos con Chronos-3 en fechas pasadas que no han visto y publica el error medido: entre 8 y 13 % menos que suponer que nada cambia. Bandas conformales, API REST, servidor MCP para agentes de IA y Docker. Todavía no se ha probado en un centro. Nació de mi tesis de máster de 2021. **[El pronóstico de hoy →](https://giocrisrai.github.io/aquaculture-environmental-forecasting/)**

`Series de tiempo` `Predicción conformal` `MCP` `FastAPI` `Acuicultura`

### krinoInsight — Plataforma de corrección con IA (investigación aplicada con Duoc UC)
Plataforma que apoya a los docentes en la corrección de entregas con rúbricas por asignatura. Ningún feedback llega al estudiante sin el visto bueno del docente. Proyecto institucional de investigación aplicada con Duoc UC, donde soy líder técnico, en curso. Lo copresenté en el Festival de Innovación y Futuro UC 2025. Con el equipo soy coautor de la comunicación «Krino Insight: retroalimentación asistida por IA generativa», presentada en el V CIIDES 2026 (congreso internacional, UNAB) y seleccionada como capítulo de un libro de la editorial Dykinson (en preparación), y de la ponencia «IA generativa en la retroalimentación educativa», presentada en SOCHEDI 2026, el XXXVIII Congreso Chileno de Educación en Ingeniería (Universidad Católica de Temuco); además, recibí el certificado de ponente del IV CIIDES 2025. El trabajo del equipo también se presentó en el 10° Seminario de Innovación e Investigación Docente UC. *Código y detalles internos privados.*

`LLMs` `Human-in-the-loop` `Azure` `EdTech`

### [Duckietown DB21-J4](https://github.com/Giocrisrai/duckietown-db21j4-autonomy) — Stack de autonomía modernizado
Detección YOLO26 entrenada fuera del robot y desplegada con TensorRT en una Jetson Nano EOL (mAP50 0.937), seguimiento de carril por visión clásica, planificación A*/BFS, entorno Gymnasium + PPO. 404 tests y simulación sin robot.

`YOLO` `TensorRT` `ROS` `Jetson` `RL`

### [Revisor de código con IA](https://github.com/Giocrisrai/teaching_assistant_in_code_review) — Corrección de código con rúbrica
Aplicación web que evalúa código de estudiantes contra una rúbrica con Google Gemini y entrega puntaje por criterio, retroalimentación y nota final, exportable a PDF. Interfaz en inglés y español. React 19 + TypeScript, 77 pruebas, CI. **[Demo en vivo →](https://giocrisrai.github.io/teaching_assistant_in_code_review/)**

`React` `TypeScript` `Gemini` `EdTech` `Vitest`

### [guitar-practice-trainer](https://github.com/Giocrisrai/guitar-practice-trainer) — Audio en tiempo real para practicar guitarra
Software libre para practicar guitarra en macOS con el cable Rocksmith Real Tone: detección de notas en tiempo real, afinador y monitor del mástil, ejercicios corregidos en nota, afinación y tempo, y un carril para tocar piezas completas. Núcleo de audio en Python + React 19, más de 1.500 pruebas.

`DSP` `Detección de tono` `Python` `FastAPI` `React`

### [chatpdfgio](https://github.com/Giocrisrai/chatpdfgio) — RAG full-stack
Chatea con PDF, Word, presentaciones y audio. Las respuestas se fundamentan en los pasajes recuperados y citan sus páginas de origen. FastAPI + OpenAI + Pinecone + Streamlit, con un backend local que corre sin conexión, 49 pruebas y CI. **[Probar la demo de búsqueda en el navegador →](https://giocrisrai.github.io/chatpdfgio/)**

`RAG` `FastAPI` `OpenAI` `Pinecone` `Docker`

---

## Publicaciones

Pinto-Fuentes, G., González-Castro, C., **Godoy-Bonillo, G.** & Barrientos-Tereucan, G. (2026). [IA Generativa en la Retroalimentación Educativa: Transformación Académica mediante Evaluación Adaptativa Potenciada por IA](https://atenas.umcc.cu/index.php/atenas/article/view/3032). *Atenas*, 64, e10697.
Mi contribución: software, curación de datos, validación, recursos y visualización.

Pinto-Fuentes, G., González-Castro, C., **Godoy-Bonillo, G.** & Barrientos-Tereucan, G. (2026). Krino Insight: retroalimentación asistida por IA generativa. *V CIIDES 2026*, Universidad Andrés Bello. Seleccionada como capítulo de un libro de la editorial Dykinson (en preparación).

Pinto-Fuentes, G., González-Castro, C., **Godoy-Bonillo, G.** & Barrientos-Tereucan, G. (2026). IA generativa en la retroalimentación educativa. *XXXVIII Congreso Chileno de Educación en Ingeniería (SOCHEDI 2026)*, Universidad Católica de Temuco.

Registro completo: [ORCID](https://orcid.org/0000-0002-9749-3918) · [Google Scholar](https://scholar.google.com/citations?user=koPbchMAAAAJ)

---

## Docencia abierta

Publico el material de mis asignaturas en Duoc UC como repositorios que los estudiantes ejecutan en Colab o Docker:
[Machine Learning](https://github.com/Giocrisrai/mly1101-machine-learning) · [Aprendizaje por refuerzo](https://github.com/Giocrisrai/aprendizaje-refuerzo-duoc) · [Big Data](https://github.com/Giocrisrai/proyecto-big-data) · [Taller de agentes de IA](https://github.com/Giocrisrai/taller-ia-agentes-biblioteca) · [Blockchain](https://github.com/Giocrisrai/blockchain-cripto-lab).
Mentor y autor de las plantillas de la [Hackathon IA Aplicada del Congreso Social UC 2026](https://github.com/Giocrisrai/hackathon-ia-congreso-social-2026-desafio2).

---

## Stack

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kedro](https://img.shields.io/badge/Kedro-43C0F6?style=flat-square&logo=kedro&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FF6C00?style=flat-square&logo=huggingface&logoColor=white)

---

> *Construyo sistemas de IA de nivel producción — no prototipos, no demos. Sistemas reales que resuelven problemas reales.*
