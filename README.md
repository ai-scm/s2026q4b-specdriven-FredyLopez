# Taller Spec Driven Development

## **1. Spec-Driven Development (SDD)**

**Video:** [Spec-Driven Development: AI Assisted Coding Explained – IBM](https://www.youtube.com/watch?v=mViFYTwWvcM&utm_source=chatgpt.com)

### **Resumen**

El _Spec-Driven Development_ (desarrollo guiado por especificaciones) es un enfoque de desarrollo de software en el que las especificaciones del sistema se definen antes de comenzar a generar el código. Su objetivo es aprovechar las capacidades de la inteligencia artificial para acelerar el desarrollo, sin perder el control sobre los requisitos, la arquitectura y el comportamiento esperado del software.

A diferencia del enfoque conocido como _Vibe Coding_, donde el desarrollador interactúa con la IA mediante instrucciones informales y va construyendo el programa sobre la marcha, SDD propone establecer primero una descripción clara de lo que se quiere construir. Esta especificación funciona como una fuente de verdad que orienta tanto al desarrollador como a los agentes de inteligencia artificial.

### **Enfoque de desarrollo propuesto**

El proceso puede entenderse como un ciclo de trabajo en el que la intención del desarrollador se transforma progresivamente en una implementación verificable:

1. **Definir la idea y los requisitos:** establecer qué problema se quiere resolver y qué funcionalidades debe ofrecer el sistema.
2. **Crear la especificación:** documentar los comportamientos esperados, las reglas de negocio, las restricciones y los criterios de aceptación.
3. **Diseñar el plan técnico:** determinar la arquitectura y las decisiones tecnológicas necesarias para implementar la solución.
4. **Generar el código con IA:** utilizar agentes o asistentes de programación para desarrollar las funcionalidades siguiendo las especificaciones.
5. **Verificar los resultados:** ejecutar pruebas, revisar el código y comprobar que la implementación corresponde con lo solicitado.
6. **Iterar y actualizar:** corregir desviaciones y mantener alineados los requisitos, la documentación y el código.

### **Idea principal**

El valor de utilizar IA en el desarrollo no consiste únicamente en generar código más rápido, sino en proporcionarle instrucciones estructuradas y contexto suficiente para obtener resultados coherentes y confiables. En SDD, el desarrollador deja de concentrarse exclusivamente en escribir código y asume un papel más importante en la definición de requisitos, el diseño, la supervisión y la validación de las soluciones generadas.

![SDD](./01-Spec-Driven-Development.png)

## **2. La IA ha matado SCRUM**

**Video:** [La IA ha Matado a Scrum (esto es lo que viene Ahora) – Javier Garzás](https://www.youtube.com/watch?v=jrTrihcZZlc&utm_source=chatgpt.com)

### **Resumen**

El video plantea cómo la inteligencia artificial generativa está transformando la manera en que se desarrolla software y cuestiona si las prácticas tradicionales de Scrum siguen siendo adecuadas para los equipos que trabajan intensivamente con herramientas de IA.

Scrum surgió en un contexto donde el desarrollo de software dependía principalmente del trabajo manual de los desarrolladores. Por esta razón, prácticas como los Sprints, las reuniones diarias (_Daily Meetings_), los roles de Product Owner y Scrum Master, y las historias de usuario estaban orientadas a organizar el trabajo de equipos humanos y controlar el avance de las tareas.

Sin embargo, con la llegada de herramientas de inteligencia artificial capaces de generar código, implementar funcionalidades y realizar pruebas, los tiempos y la distribución del trabajo están cambiando. Muchas actividades que antes requerían varios días de desarrollo pueden realizarse en mucho menos tiempo. Esto cuestiona la necesidad de mantener las mismas estructuras y ceremonias de gestión.

El autor no plantea simplemente reemplazar Scrum por IA, sino que propone repensar la organización de los equipos y los procesos de desarrollo para aprovechar las nuevas capacidades tecnológicas.

### **Cambios que la IA introduce en Scrum**

El video identifica varios elementos del modelo tradicional que comienzan a perder vigencia o necesitan evolucionar:

1. **Sprints:** la velocidad de generación de código mediante IA cuestiona la necesidad de organizar todo el trabajo en ciclos fijos de duración determinada.
2. **Daily Meetings:** cuando los equipos son más pequeños y la IA automatiza parte del trabajo, algunas reuniones de seguimiento pueden dejar de aportar el mismo valor.
3. **Roles tradicionales:** las responsabilidades del Product Owner y del Scrum Master pueden transformarse, dando mayor importancia a la definición del producto, la toma de decisiones y la coordinación del trabajo asistido por IA.
4. **Historias de usuario:** las instrucciones generales pueden resultar insuficientes para los agentes de IA, por lo que se necesitan especificaciones más precisas que describan comportamientos y criterios de aceptación.
5. **Control de calidad:** ya no basta con comprobar que el código funciona; también es necesario verificar que la IA haya entendido correctamente los requisitos y que la solución cumpla con las expectativas del negocio.

### **Nuevo enfoque de desarrollo**

El autor plantea una evolución hacia modelos de trabajo donde los humanos y los agentes de IA colaboran durante todo el ciclo de vida del software.

Se destaca un modelo de doble carril:

- **Discovery:** se concentra en investigar, comprender las necesidades de los usuarios, validar ideas y definir qué producto o funcionalidades se deben construir.
- **Delivery:** se concentra en implementar, probar y entregar las soluciones mediante herramientas de IA y procesos de desarrollo asistidos.

En este contexto, el trabajo humano adquiere mayor importancia en la definición del problema, las decisiones estratégicas, la supervisión de la IA y la validación del resultado final.

### **Idea principal**

La inteligencia artificial no solamente está acelerando la programación, sino que está cambiando la manera de organizar y gestionar el desarrollo de software. El principal desafío deja de ser exclusivamente escribir código y pasa a ser definir correctamente qué se necesita construir, orientar a la IA y garantizar que el resultado realmente aporte valor. Por tanto, los equipos deben evolucionar sus metodologías y prácticas de trabajo, conservando los principios útiles de Scrum, pero adaptándolos a las nuevas capacidades de la inteligencia artificial.

![Scrum ha muerto](./02-IA-Scrum.png)

## Segunda parte - entorno

### Tecnologías y entorno seleccionado

Existen diferentes tecnologías para trabajar con desarrollo de software asistido por inteligencia artificial. Algunas, como Cursor, Windsurf y Kiro, ofrecen entornos de desarrollo que integran agentes de IA para comprender y modificar proyectos. Otras, como Claude Code, OpenCode y Codex CLI, permiten interactuar con agentes directamente desde la terminal. También existen herramientas enfocadas en metodologías de desarrollo, como **GitHub Spec Kit**, que propone un proceso estructurado de desarrollo guiado por especificaciones (_Spec-Driven Development_). Su objetivo es convertir una idea en requisitos, planes técnicos y tareas concretas que posteriormente pueden ser implementadas y verificadas por un agente de IA.

Para realizar la experimentación seleccioné **Cursor**, un entorno de desarrollo basado en Visual Studio Code que integra inteligencia artificial para analizar el código, comprender la estructura de un proyecto, generar nuevas funcionalidades, modificar archivos y ayudar a detectar errores. Su agente permite trabajar con instrucciones en lenguaje natural y participar en diferentes etapas del desarrollo, desde la comprensión de los requisitos hasta la implementación y revisión de los resultados.

La diferencia principal es que GitHub Spec Kit proporciona una metodología y una estructura para organizar el desarrollo a partir de especificaciones, mientras que Cursor proporciona el entorno y las herramientas de IA con las que se puede trabajar sobre el código. Ambas tecnologías pueden complementarse: es posible utilizar las especificaciones propuestas por Spec Kit y apoyarse en Cursor para implementarlas.
