---
id: gemini
title: "Gemini"
sidebar_label: "🗒️ Gemini"
description: "Gemini"
slug: /gemini
keywords: [inteligencia]
hide_title: true
---

![](img/antigravity.jpg)

## **Gemini**


## **Skill**

El término **«skill»** (habilidad) tiene dos acepciones prácticas fundamentales según el entorno en el que se trabaje:

1. **Creación de versiones personalizadas en Gemini (Gems / Instrucciones Personalizadas):** En la plataforma web de Google Gemini, una "skill" se implementa configurando un **Gem** (un asistente especializado con directrices fijas de comportamiento, rol y formato).

2. **Desarrollo de habilidades de agentes autónomos (Procedural Skills / Function Calling):** En sistemas agenticos (como LangChain o agentes autónomos impulsados por modelos Gemini), una *skill* es un procedimiento formal, ejecutable y modular (mediante archivos estructurados o herramientas de código) que el modelo invoca para realizar tareas complejas.

El **paso a paso metódico** para desarrollar una nueva *skill* en ambos escenarios, se presenta en dos enfoques.



### "Gem" Especializado

Un Gem permite encapsular una personalidad experta, un conjunto de reglas operativas y un flujo de trabajo predeterminado para que no tengas que repetir las instrucciones en cada conversación.

#### Paso 1: Definir el alcance y el objetivo de la habilidad
Antes de escribir, delimita exactamente qué problema resolverá la habilidad:
* ¿Cuál es su función concreta? (Ejemplo: *Auditor de bases de licitación pública*, *Redactor en Lenguaje Claro*, o *Generador de minutas ejecutivas*).
* ¿Qué entradas recibirá del usuario y qué estructura de salida debe generar obligatoriamente?.

#### Paso 2: Redactar las instrucciones maestras bajo el marco CRTF
La efectividad de un Gem depende de la calidad de su *System Prompt*. Utiliza la estructura metodológica **CRTF** (Contexto, Rol, Tarea, Formato):
* **Contexto:** Establece el entorno y el propósito general del trabajo.
* **Rol (Persona):** Asigna la identidad técnica del modelo (por ejemplo: *"Actúa como un Especialista en Gestión Documental del Estado..."*).
* **Tarea:** Enumera de manera secuencial los pasos que debe seguir (incorporando la técnica de *Chain-of-Thought* o razonamiento paso a paso).
* **Formato:** Define el estándar de entrega visual (tablas en Markdown, esquemas, listas de viñetas cortas o esquemas JSON estructurados).

#### Paso 3: Configurar el Gem en la interfaz de Gemini
1. Accede a la plataforma de **Google Gemini** e inicia sesión con tu cuenta.
2. En el menú lateral izquierdo, haz clic en **Gestor de Gems** (*Gem Manager*) o **Nuevo Gem**.
3. Asigna un **Nombre descriptivo** a la habilidad (ejemplo: `Auditor-Compras-Publicas`) y una breve descripción.
4. En el campo de **Instrucciones**, pega el *System Prompt* diseñado en el Paso 2.

#### Paso 4: Cargar fuentes de conocimiento base (Archivos de Referencia)
Si la *skill* requiere responder sobre reglamentos internos, manuales o decretos específicos que el modelo desconoce de fábrica:
* Sube los archivos en formatos estándar (PDF, Markdown o documentos de texto) en la sección de conocimiento adjunto del Gem, permitiendo que el sistema funcione con una arquitectura de recuperación contextual precisa.

#### Paso 5: Pruebas, calibración y control de alucinaciones
* **Casos de prueba:** Introduce entradas con información incompleta, textos con errores y consultas fuera de alcance para verificar que el Gem mantenga su rol y declare honestamente cuando carezca de datos.
* **Ajuste iterativo:** Si el Gem se desvía en el tono o la extensión, incorpora restricciones positivas adicionales o ejemplos resueltos (*Few-Shot Prompting*) dentro de las instrucciones.

<br/>

### *Skill* en Código

Si estás desarrollando una aplicación o un flujo agentico (por ejemplo, con **LangChain** o **LangGraph** conectado al modelo `gemini-1.5-pro` o `gemini-1.5-flash`), una *skill* es una **herramienta (*Tool*) con llamada a funciones (*Function Calling*)**:

```mermaid
flowchart LR
    A["1. Definir la función<br/>(Lógica + Schema)"] 
    B["2. Vincular herramienta<br/>al modelo Gemini"] 
    C["3. Ejecución y loop<br/>agéntico (ReAct)"]

    A --> B
    B --> C
```

#### Paso 1: Diseñar la función en Python con tipado estricto
El modelo de lenguaje necesita comprender con exactitud qué hace la función y qué parámetros requiere. El *docstring* actúa como la instrucción semántica que lee Gemini:

```python showLineNumbers
from langchain.tools import tool

@tool
def auditar_plazo_licitacion(dias_publicacion: int, tipo_licitacion: str) -> str:
    """
    Evalúa si los días de publicación de una licitación cumplen con la normativa legal vigente.
    
    Argumentos:
        dias_publicacion (int): Número de días corridos que la licitación estuvo abierta.
        tipo_licitacion (str): Categoría de la compra (ej. 'menor', 'mayor', 'urgencia').
    """
    minimo_legal = 10 if tipo_licitacion.lower() == "menor" else 20
    
    if dias_publicacion < minimo_legal:
        return f"ALERTA: El plazo de {dias_publicacion} días es inferior al mínimo normativo de {minimo_legal} días."
    return f"CONFORME: El plazo de {dias_publicacion} días cumple con el estándar legal ({minimo_legal} días)."
```

#### Paso 2: Vincular la herramienta al modelo Gemini
Se inicializa el modelo de Google Gemini y se le enlaza la herramienta mediante el mecanismo nativo de enlace de funciones (*tool binding*):

```python
from langchain_google_genai import ChatGoogleGenerativeAI

# Inicialización del modelo fundacional
llm = ChatGoogleGenerativeAI(model="gemini-1.5-pro", temperature=0)

# Enlazar la herramienta para que Gemini sepa cuándo y cómo invocarla
herramientas = [auditar_plazo_licitacion]
llm_con_habilidades = llm.bind_tools(herramientas)
```

#### Paso 3: Estructurar el Prompt y el Orquestador (Loop Agéntico)
Se crea la plantilla del agente para que razone antes de actuar (utilizando el paradigma **ReAct** o llamada estructurada de herramientas):

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import create_tool_calling_agent, AgentExecutor

prompt_agente = ChatPromptTemplate.from_messages([
    ("system", "Eres un asistente de auditoría pública. Utiliza siempre las herramientas disponibles para verificar plazos y reglas."),
    MessagesPlaceholder(variable_name="chat_history"),
    ("human", "{input}"),
    MessagesPlaceholder(variable_name="agent_scratchpad"),
])

# Ensamblaje del agente
agente = create_tool_calling_agent(llm_con_habilidades, herramientas, prompt_agente)
ejecutor = AgentExecutor(agent=agente, tools=herramientas, verbose=True)
```

#### Paso 4: Ejecución y Validación
Al enviar una consulta en lenguaje natural:
```python
resultado = ejecutor.invoke({
    "input": "Revisa una licitación de tipo 'menor' que estuvo publicada solo 6 días.",
    "chat_history": []
})
print(resultado["output"])
```
* **Qué hace el sistema internamente:** Gemini lee la consulta, deduce que debe invocar la *skill* `auditar_plazo_licitacion` con los parámetros `dias_publicacion=6` y `tipo_licitacion='menor'`, ejecuta el código en el entorno y toma el resultado devuelto para formular la respuesta final fundamentada al usuario.

