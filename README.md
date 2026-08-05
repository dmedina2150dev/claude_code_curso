# Curso Claude Code

Este es el curso de Claude Code de [@Fernando Herrera](https://gist.github.com/Klerith) y [@Devtalles](https://cursos.devtalles.com/courses/claude-code-guia-completa) 

## Modulo 1: Instalación y consumo de tokens

### 1. **Instalación y configuración**
  - Instalaciones recomendadas [Link](https://gist.github.com/Klerith/58743083800c0e68d0b66f3e67ad7d1c)
  - [Claude Quickstart](https://code.claude.com/docs/es/quickstart)
  - Lectura recomendada: [Claude Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
### 2. **Revisión de precios por modelo y cómo consultar el consumo**
  - [Precios](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=quickstart_login)
  - [Precios por modelo](https://platform.claude.com/docs/es/about-claude/pricing)
  -
### 3. **Uso de Claude Code como extensión de VS Code**
  - [Claude Terminal Guide](https://code.claude.com/docs/es/terminal-guide)
  - [Claude VS Code](https://code.claude.com/docs/es/vs-code)
### 4. **Cómo crece la ventana de contexto y por qué las conversaciones largas cuestan más.**
  * LLM Stateless (Sin estado): cada mensaje se procesa de forma independiente, sin mantener un estado o contexto entre ellos. Esto significa que cada mensaje se trata como una nueva interacción, sin tener en cuenta las conversaciones anteriores.
  * Historial de conversación: cada mensaje se agrega al historial de la conversación, lo que permite que el modelo tenga en cuenta el contexto de los mensajes anteriores. Esto puede mejorar la coherencia y relevancia de las respuestas, pero también puede aumentar el costo a medida que el historial crece.

  - Contexto por mensaje:
    * __System Prompts__:Instrucciones base
      - Por ejemplo: "Eres un asistente de programación experto en Python, JavaScript y SQL. Respondes de forma clara y concisa, proporcionando ejemplos de código cuando sea necesario."
    * __Systems Tools__: Definiciones, bash, grep, lecture...
      - Por ejemplo: "grep es una herramienta de línea de comandos utilizada para buscar texto dentro de archivos. Permite buscar patrones específicos utilizando expresiones regulares y mostrar las líneas que coinciden con el patrón."
    * __Memory files__: Claude.md, auto memory, MCPs, skills, etc
      - Por ejemplo: "Claude.md es un archivo de memoria que contiene información relevante sobre el usuario, sus preferencias y su historial de interacciones. Esta información se utiliza para personalizar las respuestas y mejorar la experiencia del usuario."
    * __MCP Tools__: Definiciones de los mismos
      - Por ejemplo: "MCP (Memory Context Prompt) es una herramienta que permite almacenar información relevante sobre el usuario y su historial de interacciones. Esta información se utiliza para personalizar las respuestas y mejorar la experiencia del usuario."
    * Custom Agents: Sub-Agentes personalizados.
      - Por ejemplo: "Un sub-agente personalizado es un agente que se especializa en una tarea específica, como responder preguntas sobre programación, proporcionar recomendaciones de libros o ayudar con la planificación de proyectos. Estos sub-agentes pueden ser entrenados con información específica para mejorar su rendimiento en esa tarea."

    * Tus mensajes: Cada prompt de la conversación.
      - Por ejemplo: "¿Cómo puedo optimizar mi código Python para mejorar su rendimiento?"
    * Respuestas de Claude: Historial
    * Contexto adicional: Archivos leídos (pdfs, md, etc).
    * Resultados de herramientas: Salida de bash, resultados de búsqueda, etc.


    Recomendación: Mantener el contexto lo más pequeño posible, eliminando información irrelevante o redundante, y utilizando herramientas como la memoria para almacenar información importante sin tener que incluirla en cada mensaje.

    `/clear` para limpiar el contexto y reducir costos. (Borra Tus mensajes, Respuestas de Claude, Contexto adicional y Resultados de herramientas, pero no borra System Prompts, Systems Tools, Memory files, MCP Tools ni Custom Agents)
### 5. **Estrategias para reducir y gestionar costos (elegir modelo, limitar tokens, cache, alertas)**
  - [Estrategias para reducir costos](https://code.claude.com/docs/es/costs)
  - [Claude Cost Management](https://code.claude.com/docs/es/costs#reduce-token-usage)
  - [Claude install plugins](https://code.claude.com/docs/es/discover-plugins#code-intelligence)
### 6. **Configuraciones personales para optimizar el flujo de trabajo**
 
  - [Skills.sh](https://www.skills.sh/) es una plataforma que permite a los desarrolladores crear y compartir habilidades personalizadas para Claude. Estas habilidades pueden ser utilizadas para automatizar tareas, mejorar la productividad y personalizar la experiencia de usuario.
  - [Skills.sh Documentation](https://docs.skills.sh/) proporciona información detallada sobre cómo crear, configurar y utilizar habilidades en Skills.sh.

## Modulo 2: Claude Code con Modelos Ollama

- [Guia para la instalación](https://gist.github.com/Klerith/afaf750d5172a648fe262cd12b4cd7d8) - by [@Fernando Herrera](https://gist.github.com/Klerith)

## Modulo 3: Fundamentos de Claude Code 101

- Como funciona el ciclo del agente 
- Como gestionar la memoria persistente y como aprovechar sus capacidades para escribir
- Depurar e implementar código de forma autonoma.

### 1. **Comprender el ciclo del agente y la navegación por tu código**
  - [Claude Code Desempaquetado](https://ccunpacked.dev/)
  - `claude --resume "nombre-del-resumen"` para reanudar el contexto de un proyecto y continuar trabajando.
### 2. **Configura memoria persistente para mantener contexto entre sesiones**
### 3. **Depura errores e implementa funcionalidades con Git integrado**
### 4. **Usa entradas multimodales para enriquecer el contexto del agente**