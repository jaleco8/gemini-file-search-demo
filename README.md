# Codelab: RAG con Google Gemini File Search

Esta es una adaptación al español del [README original en inglés](README.en.md) del proyecto de Darren “Dazbo” Lester. El repositorio original es [derailed-dash/gemini-file-search-demo](https://github.com/derailed-dash/gemini-file-search-demo); esta copia está en [jaleco8/gemini-file-search-demo](https://github.com/jaleco8/gemini-file-search-demo).

Recursos: [codelab de Google](https://codelabs.developers.google.com/gemini-file-search-for-rag) · [artículo del autor](https://medium.com/google-cloud/using-gemini-file-search-tool-for-rag-a-rickbot-blog-b6c4f117e5d3) · [documentación de ADK](https://google.github.io/adk-docs/).

## Introducción

Este laboratorio muestra cómo usar Gemini File Search para incorporar generación aumentada por recuperación (RAG) a una aplicación con agentes. File Search ingiere e indexa documentos y se encarga de dividirlos en fragmentos, generar sus representaciones vectoriales y gestionar el índice.

Aprenderás a crear un **File Search Store**, cargar documentos, consultar su contenido desde un agente con el SDK de Google Gen AI y combinar File Search con Google Search mediante agentes de Google Agent Development Kit (ADK).

El recorrido parte de un agente sin RAG, crea un almacén con un notebook de Jupyter y termina con un agente de ADK que utiliza dos agentes especialistas como herramientas.

## ¿Qué es RAG?

Un modelo puede no conocer información privada, reciente o específica de una organización, y puede producir una respuesta incorrecta cuando le falta contexto. Incluir todos los documentos directamente en cada solicitud tampoco escala bien: aumenta la latencia y el costo, consume la ventana de contexto y puede dificultar que el modelo identifique lo relevante.

RAG busca fragmentos pertinentes en fuentes externas y los proporciona al modelo junto con la pregunta. Una implementación típica divide los documentos, genera *embeddings* o vectores y los indexa para recuperar contenido relacionado semánticamente.

![Descripción general de RAG](media/rag.png)

Gemini File Search gestiona esas tareas para que no tengas que implementar por separado el procesamiento y el índice vectorial de este ejemplo.

## Requisitos y preparación

### Proyecto de Google Cloud

Necesitas un proyecto de Google Cloud. Puedes usar uno existente o [crear uno](https://console.cloud.google.com/projectcreate). Comprueba que tenga la [facturación habilitada](https://docs.cloud.google.com/billing/docs/how-to/verify-billing-enabled). Revisa los precios y límites vigentes antes de ejecutar el laboratorio: pueden cambiar según el servicio y el uso.

### Clonar el repositorio

En una terminal local o en [Cloud Shell Editor](https://ide.cloud.google.com/):

```bash
git clone https://github.com/jaleco8/gemini-file-search-demo.git
cd gemini-file-search-demo
```

Archivos principales:

```text
gemini-file-search-demo/
├── app/
│   ├── basic_agent_adk/agent.py  # Agente ADK con Google Search
│   ├── rag_agent_adk/
│   │   ├── agent.py              # Agente ADK con File Search y Google Search
│   │   └── tools_custom.py       # Adaptador para File Search
│   ├── sdk_agent.py              # Agente con el SDK y Google Search
│   └── sdk_rag_agent.py          # Agente con el SDK y File Search
├── data/
│   ├── story.md                  # Historia original en inglés
│   └── story.es.md               # Historia traducida al español
├── notebooks/file_search_store.ipynb
├── .env.template                 # Plantilla de variables de entorno
├── Makefile
├── pyproject.toml
├── README.en.md                # Guía original en inglés
└── README.md                   # Guía en español
```

La historia de `data/story.es.md`, «La incursión del agujero de gusano», trata sobre el comandante Dazbo y su escuadrón de naves conscientes. Funciona como una base de conocimiento con datos específicos para probar la recuperación. Los nombres de las naves se conservan en inglés.

### Instalar dependencias

El `Makefile` simplifica los comandos en Linux, macOS o Windows con WSL. Si no tienes `make`, usa el comando equivalente:

```bash
make install

# Sin make:
uv sync --extra jupyter
```

![Instalación en Cloud Shell Editor](media/make-install.png)

### Configurar la clave de Gemini

Crea una clave de la Gemini Developer API en [Google AI Studio](https://aistudio.google.com/), siguiendo la [guía de claves de API](https://ai.google.dev/gemini-api/docs/api-key). Mantén la clave privada.

Copia la plantilla de entorno incluida en el repositorio a un archivo `.env` y configura sus valores. El README original muestra estas variables:

```bash
export GEMINI_API_KEY="your-api-key"
export MODEL="gemini-2.5-flash"
export STORE_NAME="demo-file-store"
```

Sustituye `your-api-key` por tu clave y carga las variables:

```bash
source .env
```

## 1. Probar el agente básico

El archivo `app/sdk_agent.py` crea un cliente `genai.Client` y habilita la herramienta `google_search`. No utiliza RAG.

```bash
make sdk-agent

# Sin make:
uv run python app/sdk_agent.py
```

Prueba primero una pregunta general:

```text
¿Cuál es el precio de las acciones de Google?
```

El agente puede usar Google Search para buscar información actual. Después, pregunta por la historia:

```text
¿Quién pilota la nave Too Many Pies?
```

Sin acceso al documento, el agente puede no responder correctamente o inventar una respuesta. La historia presenta las naves como conscientes y pilotadas por IA; conviene comprobar que la respuesta respete ese dato. Escribe `quit` para salir.

## 2. Conocer Gemini File Search

![Gemini File Search y RAG](media/FileSearch.png)

Gemini File Search combina un sistema RAG gestionado con una herramienta que puedes conectar a un agente a través de la API de Gemini. Los documentos se procesan y sus representaciones se guardan en un **File Search Store**.

Entre sus funciones están la carga de distintos formatos y el uso de metadatos personalizados para filtrar documentos. Consulta la [documentación de File Search](https://ai.google.dev/gemini-api/docs/file-search) para conocer los formatos, las restricciones y los precios actuales.

El flujo tiene dos fases: crear el almacén y cargar los archivos; después, consultar el almacén desde el agente.

## 3. Crear el almacén y cargar la historia

Abre `notebooks/file_search_store.ipynb` y ejecuta sus celdas en orden. Si el editor lo solicita, instala las extensiones de Jupyter y selecciona como kernel el entorno `.venv` del proyecto.

1. Ejecuta la celda de configuración e importaciones.
2. Ejecuta la celda **Local Only** para cargar las variables de entorno y después inicializa el cliente de Gemini.
3. Ejecuta la función auxiliar que busca un almacén por nombre.
4. Crea el almacén y usa **View Store** para comprobar su contenido. Al principio debería estar vacío.
5. Ejecuta la celda que configura la ruta de `data/` y la que define las funciones de carga. Estas funciones también extraen metadatos con Gemini.
6. El notebook carga todos los archivos de `data/` por defecto. Para cargar solo la historia en español, sustituye en la celda de carga `files_to_upload = glob.glob(f"{UPLOAD_PATH}/*")` por `files_to_upload = glob.glob(f"{UPLOAD_PATH}/story.es.md")`. Ejecuta después la celda. Si ya existe un archivo con el mismo nombre, el notebook elimina la versión anterior antes de subir la nueva.

![Notebook de administración del almacén](media/file_search_store_mgmt_notebook.png)

Si cambiaste `data/story.es.md` después de haberlo cargado, vuelve a ejecutar la carga para actualizarlo. Si ya cargaste `story.md` en el mismo almacén, seguirá allí: usa un almacén nuevo o elimina ese documento desde el notebook si quieres consultar únicamente la versión en español.

## 4. Probar el agente con RAG

Revisa `app/sdk_rag_agent.py`. La función `get_store` busca el almacén por su nombre visible. Una vez encontrado, el código lo conecta a la herramienta File Search:

```python
file_search_tool = types.Tool(file_search=types.FileSearch(file_search_store_names=[store.name]))
```

Ejecuta el agente:

```bash
make sdk-rag-agent

# Sin make:
uv run python app/sdk_rag_agent.py
```

Repite la pregunta anterior o prueba alguna de estas:

```text
¿Quién pilota la nave Too Many Pies?
¿Cuántas toneladas de municiones transporta Too Many Pies?
¿Qué nave destruye la nave nodriza y cómo lo hace?
```

La historia indica que las naves son pilotadas por IA, que Too Many Pies lleva **258 toneladas** de municiones y que Attitude Adjuster dispara contra el emisor de la nave nodriza. Comprueba las respuestas y sus referencias al documento. La respuesta y el número de fragmentos recuperados pueden variar. Escribe `quit` para salir.

## 5. Probar el agente básico con ADK

ADK es un framework modular de código abierto para crear y orquestar agentes. En `app/basic_agent_adk/agent.py` encontrarás:

- `root_agent`, que interactúa con el usuario y contiene la instrucción principal.
- `SearchAgent`, que utiliza `google.adk.tools.google_search`.

El agente principal usa al especialista como herramienta mediante:

```python
tools=[AgentTool(agent=search_agent)],
```

La instrucción del ejemplo pide al agente que busque una sola vez y que indique si no encuentra información relevante. Para probarlo, inicia la interfaz web:

```bash
make adk-playground

# Sin make:
uv run adk web app --port 8501 --reload_agents
```

En local, abre `http://127.0.0.1:8501`. En Cloud Shell Editor, usa **Web preview** con el puerto `8501`. Selecciona `basic_agent_adk` y prueba tanto una pregunta general como una pregunta sobre la historia. La interfaz muestra cuándo el agente principal delega en `SearchAgent`.

## 6. Combinar File Search y Google Search con ADK

Revisa `app/rag_agent_adk/agent.py`. El agente principal coordina dos especialistas:

- `RagAgent`: consulta la base de conocimiento mediante File Search.
- `SearchAgent`: busca información general mediante Google Search.

El archivo `app/rag_agent_adk/tools_custom.py` implementa `FileSearchTool`, un adaptador que incorpora la configuración de `file_search_store_names` a la solicitud del modelo. La instrucción del agente principal indica que pruebe primero `RagAgent` y, si no obtiene una respuesta útil, use `SearchAgent`.

El ejemplo separa las herramientas en agentes especialistas porque, según el README original, Google Search y File Search no se podían utilizar juntos en una misma solicitud a un agente en el momento de escribirlo. Esa compatibilidad puede cambiar; consulta la documentación vigente.

Con la interfaz web abierta mediante `make adk-playground`, selecciona `rag_agent_adk`. Haz una pregunta sobre la historia y otra sobre información general para observar qué especialista utiliza.

## Resultado

Has comparado un agente sin acceso al documento con otro que consulta un almacén de File Search, y has visto cómo el patrón **Agent-as-a-Tool** permite coordinar especialistas en ADK. La historia proporciona datos concretos para observar el efecto de la recuperación sobre las respuestas.
