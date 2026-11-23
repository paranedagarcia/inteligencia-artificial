---
id: notebook
title: "Gemini Notebook"
sidebar_label: "🗒️ Gemini Notebook"
description: "Gemini Notebook como herramienta de aprendizaje tutelar."
slug: /notebook
keywords: [inteligencia, gobernanza, automatizacion, gestion, publica]
hide_title: true
---

## **Gemini Notebook**

![](img/notebook-info.jpg)

**Gemini Notebook**, anteriormente conocido como **NotebookLM**, es un entorno de investigación asistido por inteligencia artificial desarrollado por **Google** que basa sus respuestas estrictamente en los materiales proporcionados por el usuario. Es un asistente de investigación y cuaderno de trabajo impulsado por IA diseñado bajo el principio de **anclaje estricto en fuentes** (*source-grounding*). A diferencia de los modelos de chat convencionales que responden a partir de conocimiento general de internet, Gemini Notebook basa sus respuestas, análisis y generaciones exclusivamente en los documentos y materiales que tú decides proporcionarle, respaldando cada afirmación con citas directas y verificables.

La plataforma cuenta con una interfaz organizada en **tres paneles** dedicados a la gestión de fuentes, la interacción mediante chat con citas verificables y la creación de diversos materiales de estudio. Además, el sistema acepta una amplia variedad de formatos digitales de gran tamaño y permite integrar **investigaciones profundas** tanto en la web como en Google Drive. El espacio de trabajo también incluye herramientas avanzadas en su panel de estudio, como **resúmenes en audio y video**, presentaciones de diapositivas y recursos interactivos de aprendizaje. Finalmente, el servicio garantiza sólidas políticas de **privacidad y seguridad**, protegiendo la información personal y empresarial contra el uso no autorizado en el entrenamiento de modelos.


Una guía integral de Notebook, desde lo fundamental hasta los flujos de trabajo más avanzados.


### Nivel 1: Anatomía de la Interfaz y Filosofía Central

Cuando abres [Gemini Notebook](https://notebooklm.google.com), encontrarás una interfaz dividida en **tres paneles complementarios**:

1. **Panel Izquierdo (Fuentes / Sources)**: Es la biblioteca de tu cuaderno. Aquí agregas, organizas y seleccionas los materiales sobre los que trabajará la IA.
2. **Panel Central (Chat)**: El espacio de diálogo analítico. Aquí formulas preguntas, pides comparaciones, solicitas explicaciones y recibes respuestas con citas interactivas.
3. **Panel Derecho (Studio / Estudio)**: El taller de producción. Contiene tus notas de trabajo y te permite generar artefactos multimedia interactivos (audios, videos, presentaciones, mapas mentales, cuestionarios e infografías).



### Nivel 2: Carga y Gestión Estratégica de Fuentes

El valor de lo que obtienes depende directamente de la calidad de tus fuentes. 

#### Tipos de fuentes admitidas
Puedes importar una amplia variedad de formatos:
* **Archivos locales**: Documentos PDF, Microsoft Word (`.docx`), PowerPoint (`.pptx`), archivos de texto plano (`.txt`), Markdown (`.md`) y hojas de cálculo o datos tabulares (`.csv`).
* **Google Workspace**: Google Docs, Google Slides y Google Sheets enlazados directamente desde tu Google Drive.
* **Audio local**: Archivos de audio (`.mp3`, `.wav`, `.m4a`, etc.) que Gemini Notebook transcribe automáticamente al importarlos.
* **Contenido web y multimedia**: Enlaces a páginas web públicas, libros de Google Play Books y URLs públicas de YouTube (de las cuales extrae la transcripción oficial o subtítulos).
* **Texto pegado directo**: Fragmentos de texto o apuntes copiados manualmente.

#### Reglas de capacidad
* Cada fuente individual puede contener hasta **500.000 palabras** o **200 MB**.
* En planes avanzados como Google AI Pro, puedes cargar hasta **300 fuentes por cuaderno** y crear hasta 500 cuadernos.

#### Búsqueda de fuentes desde la app
No necesitas buscar todo manualmente en el navegador:
* **Fast Research**: Escribe una consulta en el buscador del panel de fuentes para encontrar páginas web o documentos de tu Drive e importarlos con un clic.
* **Deep Research**: Modo de investigación profunda que examina decenas de páginas web relevantes, genera un informe estructurado y te permite seleccionar qué fuentes descubiertas incorporar al cuaderno.



### Nivel 3: Dominio del Chat, Citas y Toma de Notas

El chat no es un buscador de palabras clave tradicional; comprende conceptos y sintetiza ideas entre múltiples documentos simultáneos.

1. **Citas interactivas y trazabilidad**:
   * Cada afirmación que proviene de tus materiales incluye un número de cita (por ejemplo, ``). Al hacer clic en él, la interfaz abre de inmediato la fuente correspondiente y resalta el pasaje exacto donde se encuentra la evidencia.

2. **Filtrado selectivo de fuentes**:
   * En el panel izquierdo, cada fuente cuenta con una **casilla de verificación**. 
   * Si marcas solo dos documentos de los diez que tienes, el chat y el Studio responderán tomando en cuenta **únicamente esas dos fuentes seleccionadas**. Esto es ideal para contrastar dos autores o aislar una versión de un proyecto sin mezclar datos.

3. **Fijar ideas en Notas**:
   * Al final de cada respuesta del chat verás la opción **Guardar en nota** (*Save to note*). Al pulsarla, la respuesta se añade como una tarjeta en el panel de Studio para que no pierdas conclusiones valiosas.



### Nivel 4: Creación de Artefactos en Studio

El panel Studio transforma el texto de tus fuentes en formatos listos para estudiar, presentar o compartir:

* **Audio Overview (Podcasts con IA)**:
  * Genera una conversación auditiva entre dos anfitriones de IA que analizan tus documentos de manera natural.
  * **Formatos disponibles**:
    * *Deep Dive* (conversación profunda y dinámica entre dos anfitriones).
    * *The Brief* (resumen ejecutivo de alta síntesis en menos de dos minutos).
    * *The Critique* (evaluación crítica y constructiva de un ensayo, informe o propuesta).
    * *The Debate* (debate formal entre dos perspectivas contrapuestas).
  * **Modo interactivo (*Interactive mode*)**: Te permite unirte mediante tu voz durante la reproducción y hacer preguntas directas a los anfitriones para que profundicen en algún punto.

* **Video Overview**:
  * Produce videos explicativos animados a partir de tus fuentes.
  * Formatos como *Explainer* (análisis guiado), *Short* (clips rápidos de ~60 segundos) o *Cinematic* (narrativa visual inmersiva). Permite elegir estilos artísticos como Acuarela, Whiteboard, Anime o Retro Print.
  
* **Slide Decks (Presentaciones)**:
  * Convierte tus documentos en presentaciones estructuradas para lectura o exposición.
  * **Co-creación**: Puedes activar la revisión del esquema (*outline*) antes de generar la versión final, editar diapositivas específicas dentro del visor y exportar el resultado a PDF o PowerPoint (`.pptx`).

* **Mind Maps (Mapas Mentales)**:
  * Genera una vista en árbol de los conceptos clave de tus fuentes, permitiendo explorar relaciones temáticas de forma visual.

* **Flashcards y Quizzes**:
  * Diseña tarjetas de memorización interactivas y exámenes de opción múltiple o respuesta corta para repasar y poner a prueba tus conocimientos.

* **Infografías y Reportes**:
  * Diseños visuales sintéticos o documentos estructurados de texto (guías de estudio, resúmenes ejecutivos y preguntas frecuentes).

---

### Nivel 5: Estrategias y Flujos de Trabajo Avanzados

Para aprovechar Gemini Notebook al máximo nivel profesional o académico:

1. **El bucle de iteración (Convertir notas en fuentes)**:
   * Puedes escribir reflexiones personales o editar notas guardadas en el panel Studio y hacer clic en los tres puntos para **convertir esa nota en una nueva fuente**.
   * De este modo, la IA puede razonar cruzando tus propias conclusiones previas con los documentos originales.
2. **Prompts de dirección (*Custom Steering*)**:
   * Al generar audios, videos o presentaciones, no te limites al botón automático. Usa la opción de personalización para dar instrucciones específicas: *"Enfócate exclusivamente en las implicaciones financieras del capítulo 3"* o *"Dirige la explicación a una audiencia no técnica"*.
3. **Sincronización continua con Google Drive**:
   * Si trabajas con archivos de Google Docs o Sheets vinculados desde Drive, Gemini Notebook sincroniza automáticamente los cambios realizados en el archivo original sin necesidad de volver a subirlo.
4. **Colaboración y uso compartido seguro**:
   * **Compartir Cuaderno Completo**: Puedes invitar a colaboradores como Lectores (*Viewer*) o Editores (*Writer*).
   * **Modo Solo Chat (*Chat-only*)**: Permite que otras personas conversen con tu cuaderno y hagan preguntas a las fuentes sin tener acceso a descargar ni ver los archivos fuente originales.

---

### Recursos oficiales

Para profundizar puedes acceder a los siguientes recursos de notebook:

* [Aprende sobre Gemini Notebook en el Centro de Ayuda oficial](https://support.google.com/notebooklm/answer/16164461)
* [Guía para agregar o descubrir fuentes](https://support.google.com/notebooklm/answer/16215270)
* [Cómo generar un Audio Overview](https://support.google.com/notebooklm/answer/16212820)
* [Cómo generar presentaciones (Slide Decks)](https://support.google.com/notebooklm/answer/16757456)
* [Cómo generar Video Overviews](https://support.google.com/notebooklm/answer/16454555)


---
## **Aplicaciones gestionadas**


<center>
<figure>
![](img/nbk-aplicaciones.jpg)
<figcaption>Notebook permite conectar con una serie de aplicaciones, desde luego toda la suite de Google.</figcaption>
</figure>
</center>
