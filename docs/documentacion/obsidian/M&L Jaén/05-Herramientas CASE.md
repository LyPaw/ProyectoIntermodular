---
tags:
  - ml-jaen
  - documentacion
  - herramientas-case
---

# 5. Herramientas CASE

Volver al [[00-Índice.md]]. Anterior: [[04-Prototipo.md]].

Las herramientas CASE (Computer-Aided Software Engineering) automatizan tareas del desarrollo y apoyan la aplicación de una metodología. Se clasifican en herramientas *upper*, que asisten al análisis y al diseño, y *lower*, que apoyan la programación, las pruebas y la implantación. Una herramienta no sustituye al proceso: lo facilita.

Para el análisis y el diseño se utiliza un editor de diagramas, como draw.io o StarUML, con el que se elaboran los casos de uso y los diagramas de flujo. Los requisitos y el pseudocódigo se redactan en Markdown, formato que permite su control junto al código.

Para la programación se emplea Android Studio como entorno de desarrollo integrado. Kotlin y Jetpack Compose constituyen el lenguaje y la biblioteca de interfaz, y Gradle gestiona las dependencias y la compilación del proyecto.

Las pruebas se realizan en el emulador de Android y en un dispositivo físico conectado por USB.

Para la implantación, Gradle genera el APK y se utiliza la herramienta de instalación del SDK para cargarlo en el terminal. El control de versiones se lleva con Git y GitHub, que permiten conservar el registro de la V1 y recuperar estados anteriores.

La documentación se mantiene en PDF y Markdown. Como herramienta futura se prevé un servicio en la nube, como Firebase, para ampliar el almacenamiento de leyendas o noticias cuando la aplicación salga de la fase inicial.

Todas las herramientas empleadas son de uso gratuito y están disponibles en el entorno de desarrollo.

## Fuentes de los diagramas y prototipos

- Diagrama de casos de uso: [[casosUso.png]]
- Prototipo visual de pantallas: [[pantallasIntermodular.png]]

---

Siguiente: [[06-Metodología.md]]

