---
tags:
  - ml-jaen
  - documentacion
  - ciclo-de-vida
---

# 3. Modelo del ciclo de vida del software

Volver al [[00-Índice.md]]. Anterior: [[02-Diseño.md]].

## 3.1. Concepto

Según Piattini, el ciclo de vida del software describe las formas de desarrollo de un proyecto desde los requerimientos del cliente hasta un sistema utilizable. Determina el orden de las actividades y las condiciones que deben cumplirse para pasar de una fase a la siguiente. Cada fase genera productos intermedios que sirven de entrada a la posterior.

El ciclo de vida indica qué obtener y en qué orden; la metodología indica cómo hacerlo. Son conceptos distintos y se tratan en apartados separados.

## 3.2. Modelos considerados

El modelo en cascada establece un flujo secuencial de análisis, diseño, programación, pruebas y explotación, con revisiones formales entre fases. Su inconveniente principal es que los cambios detectados al final obligan a rehacer etapas anteriores y el cliente no dispone de una versión funcional hasta muy avanzado el proyecto.

El modelo incremental divide el producto en entregas parciales. Cada incremento añade funcionalidad y permite obtener retroalimentación del cliente antes de continuar, lo que reduce el riesgo de desviación.

El modelo evolutivo parte de que los requisitos cambian durante el desarrollo y produce versiones sucesivamente más completas. Incluye la construcción de prototipos y el modelo en espiral. La construcción de prototipos sirve para probar soluciones parciales y confirmar lo que debe hacer el sistema; los prototipos pueden ser desechables o evolutivos. El modelo en espiral añade un análisis de riesgo a cada iteración, pero exige experiencia en la evaluación de riesgos.

## 3.3. Modelo seleccionado

Para M&L Jaén se selecciona la construcción de prototipos de forma evolutiva, combinada con un enfoque incremental. La idea general está definida, pero no lo están todos los detalles de implementación, por lo que resulta más realista construir, entregar y ajustar que cerrar los requisitos antes de programar. La versión V1 no se descarta: se conserva como base y se amplía en cada iteración.

No se adopta la cascada porque los requisitos no están totalmente cerrados y porque se requieren entregas parciales. No se adopta la espiral como modelo principal porque el análisis de riesgo exige una experiencia que no está disponible; los riesgos se registran y revisan de forma sencilla en el apartado correspondiente. La duración estimada mediante COCOMO se reparte entre varias iteraciones cortas.

## 3.4. Iteraciones previstas

- **Iteración 1, ya realizada:** estructura, navegación y datos de las treinta leyendas.
- **Iteración 2:** escáner de códigos, validación y álbum de insignias.
- **Iteración 3:** mapa con puntos de códigos y experiencias temáticas.
- **Iteración 4:** pruebas finales, instalación del APK y cierre de la documentación.

Cada iteración comprende comunicación con el cliente, planificación, diseño, construcción y evaluación. El cliente valida el resultado de cada entrega y sus observaciones se incorporan a la iteración siguiente.

---

Siguiente: [[04-Prototipo.md]]
