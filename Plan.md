# Plan IA personalizado

# Plan de 30 días: IA aplicada para desarrollador JS

**Ritmo:** 3 h/día (2 bloques de 90 min: **A** = aprender, **B** = construir). Días de repaso: ~2 h.
**Aparte:** ~1 h/día de búsqueda de empleo. **Descanso:** si lo necesitas, mueve las tareas un día; no saltes los repasos.
**↩** = reutiliza un concepto de días anteriores.
**Nota:** los planes gratuitos de APIs y hosting cambian; verifica los límites vigentes.

## Semana 1: Fundamentos y primer proyecto publicado

- [X]  **Día 1 · Mapa de IA, ML y LLMs**
A: Video de Karpathy "Intro to Large Language Models" (YouTube) y resumen de 10 líneas sin mirarlo.
B: Prepara entorno (Node, Git, GitHub, API key de Google AI Studio) y haz 3 preguntas a un chatbot.
- [ ]  **Día 2 · Tokens, contexto, temperatura, alucinaciones**
A: Lee la documentación de conceptos.
B: Mismo prompt 5 veces con temperatura 0 y 1; cuenta tokens en español vs inglés (tokenizer de OpenAI). ↩ Corrige tu resumen del día 1.
- [ ]  **Día 3 · Prompting básico (rol, contexto, formato, ejemplos)**
A: Capítulos 1-4 del Anthropic Prompt Engineering Tutorial (GitHub); promptingguide.ai.
B: 3 tareas de dev (explicar código, generar tests, revisar un PR) con prompt v1 y v2. ↩ Temperatura 0.
- [ ]  **Día 4 · Few-shot, razonamiento paso a paso, salida JSON**
A: Curso DeepLearning.AI "ChatGPT Prompt Engineering for Developers".
B: Prompt que extraiga datos de 10 textos a JSON y mide cuántos son válidos. ↩ Plantilla del día 3.
- [ ]  **Día 5 · JS asíncrono y primera llamada a un LLM**
A: javascript.info (Promises, async/await, Fetch).
B: Script en Node que llame a la API de Gemini con fetch. ↩ JSON del día 4.
- [ ]  **Día 6 · Mini-proyecto 1: extractor de datos con IA**
Herramienta de terminal que lea textos y devuelva JSON validado. README con qué hace, cómo correrlo y ejemplo. Publícalo. ↩ Días 2, 4, 5.
- [ ]  **Día 7 · Repaso espaciado**
Autoevaluación sin apuntes y revisa solo lo que fallaste.
    1. ¿Qué es un token y por qué importa para el costo? 2) ¿Qué cambia al subir la temperatura? 3) ¿Por qué alucina un LLM? 4) ¿3 elementos de un buen prompt? 5) ¿Cómo pides JSON confiable? 6) Explica `async/await` con tus palabras.

## Semana 2: Herramientas y flujos de trabajo

- [ ]  **Día 8 · Modelos cerrados vs abiertos**
A: Lee diferencias de costo, latencia y privacidad.
B: Instala un modelo pequeño con Ollama y compara 3 modelos con tus prompts de los días 3-4. ↩ Días 3 y 4.
- [ ]  **Día 9 · Asistentes de código con IA**
Refactoriza y genera tests del proyecto 1 con Copilot Free o Continue.dev. Anota sus errores y corrígelos tú. ↩ Proyecto 1.
- [ ]  **Día 10 · Conversaciones: system/user/assistant y memoria**
Convierte tu script en un chat de terminal con historial. ↩ Días 2 y 5.
- [ ]  **Día 11 · Evaluar salidas de un LLM**
10 casos de prueba para tu prompt del día 4 y script con % de aciertos. Mejora el prompt y vuelve a medir. ↩ Día 4.
- [ ]  **Día 12 · Function calling / tool use**
Dale al modelo 2 funciones JS y haz que decida cuándo llamarlas. ↩ Días 4 y 10.
- [ ]  **Día 13 · Mini-proyecto 2: asistente con herramientas y evaluación**
Une chat, herramientas y pruebas. Publícalo con README y GIF de demo. ↩ Días 10, 11, 12.
- [ ]  **Día 14 · Repaso espaciado**
    1. ¿Cómo eliges entre un modelo cerrado y uno local? 2) ¿Por qué el modelo "olvida" en conversaciones largas? 3) ¿Cómo mides si un prompt mejoró? 4) ¿Cómo funciona tool use paso a paso? 5) Repaso: ¿qué es la temperatura? 6) Repaso: ¿cómo fuerzas JSON? Más 3 preguntas aleatorias de la semana 1.

## Semana 3: Automatización, construcción y despliegue

- [ ]  **Día 15 · Embeddings y búsqueda semántica**
Embeddings de 10 frases, similitud coseno en JS y búsqueda de la más parecida a una consulta. ↩ Día 2.
- [ ]  **Día 16 · RAG: arquitectura y chunking**
A: Teoría (Microsoft "Generative AI for Beginners", GitHub).
B: Chunks con 2 tamaños distintos y compara qué recupera cada uno. ↩ Día 15.
- [ ]  **Día 17 · Construir un RAG simple**
Responde preguntas sobre un README o manual con embeddings en memoria. ↩ Días 10, 15, 16.
- [ ]  **Día 18 · Robustez: validación, errores, reintentos, costos**
Zod, reintentos y manejo de errores en el RAG; calcula costo por consulta. ↩ Días 2 y 4.
- [ ]  **Día 19 · Automatización low-code y backend**
A: Flujo en n8n que resuma un feed RSS con tu prompt del día 4.
B: Expón tu RAG como endpoint con Express. ↩ Días 4 y 17.
- [ ]  **Día 20 · Mini-proyecto 3: RAG web desplegado**
Página simple que consuma tu endpoint, API key en variable de entorno, despliegue gratis (Render o Vercel) y README. ↩ Días 11, 17, 18, 19.
- [ ]  **Día 21 · Repaso espaciado**
    1. ¿Qué es un embedding y cómo se comparan dos? 2) ¿Qué problema resuelve RAG que un prompt solo no? 3) ¿Por qué importa el tamaño del chunk? 4) ¿Qué haces si el modelo devuelve JSON inválido? 5) Repaso: ¿cómo evaluarías tu RAG? 6) Repaso: ¿qué es tool use? Mezcla semanas 1 y 2.

## Semana 4: Liderazgo y proyecto final

- [ ]  **Día 22 · Seguridad: prompt injection, privacidad, sesgos**
Ataca tu app del día 20, documenta qué pasó y aplica una mitigación (OWASP Top 10 for LLM Applications). ↩ Día 20.
- [ ]  **Día 23 · Agentes: cuándo usarlos y cuándo no**
Convierte tu asistente del día 12 en un bucle con 2 herramientas y límite de pasos (Anthropic, "Building effective agents"). ↩ Días 12, 18.
- [ ]  **Día 24 · Liderar equipos: casos de uso, build vs buy, ROI, métricas**
One-pager de un caso de uso real: objetivo, métricas, riesgos, costo (Andrew Ng, "AI for Everyone", auditar gratis). ↩ Días 11, 18, 22.
- [ ]  **Día 25 · Definir y diseñar el proyecto final**
Especificación de 1 página (problema, usuario, alcance mínimo, criterios de éxito) y diagrama en Excalidraw.
- [ ]  **Día 26 · Prototipo base**
Esqueleto funcional de extremo a extremo, sin pulir. ↩ Días 17, 23.
- [ ]  **Día 27 · Repaso espaciado general**
    1. Explica RAG a alguien no técnico. 2) ¿Cuándo NO usarías un agente? 3) ¿3 riesgos antes de lanzar una función con IA? 4) ¿Cómo justificarías el costo ante un jefe? 5) ¿Qué te falta para dominar tool use? Anota qué reforzar en los próximos 90 días.
- [ ]  **Día 28 · Proyecto final: construir**
Implementa el núcleo funcional.
- [ ]  **Día 29 · Proyecto final: calidad y despliegue**
Pruebas con % de aciertos, validación, manejo de errores, defensa contra injection y despliegue. ↩ Días 11, 18, 20, 22.
- [ ]  **Día 30 · Proyecto final: entrega**
README pulido, demo de 2 min en video (Loom u OBS), post en LinkedIn y plan de 90 días.

**Proyecto final sugerido:** asistente RAG sobre la documentación de una librería open source que uses (Node, Express...), con evaluación medible, defensas básicas y despliegue público.

**Autoevaluación general (día 27):** (1) Explica RAG a alguien no técnico. (2) ¿Cuándo NO usarías un agente? (3) ¿Qué 3 riesgos revisarías antes de lanzar una función con IA? (4) ¿Cómo justificarías el costo de un proyecto de IA ante un jefe? (5) ¿Qué te falta para dominar tool use?

### Búsqueda de empleo (~1 h/día, aparte del estudio)

| Semana | Foco |
| --- | --- |
| 1 | Pulir perfil de GitHub y LinkedIn (README de perfil, titular "Desarrollador JS enfocado en IA aplicada"). |
| 2 | Publicar tu primer post sobre el proyecto 1 o 2 y empezar a seguir empresas y reclutadores del sector. |
| 3 | Aplicar a 5-10 ofertas junior o de IA aplicada y escribir a 3 personas con un mensaje corto mostrando tu proyecto. |
| 4 | Ajustar CV con los 4 proyectos y publicar la demo final. Seguir aplicando y pedir feedback en comunidades de desarrolladores. |

Con este plan, 25 de los 30 días son práctica directa de código o prompts. Los 4 días de repaso son práctica de recuperación y el día 24 es escritura aplicada.
