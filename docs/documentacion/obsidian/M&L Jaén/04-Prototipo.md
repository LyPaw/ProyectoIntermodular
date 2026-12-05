---
tags:
  - ml-jaen
  - documentacion
  - prototipo
---

# 4. Prototipo de la aplicación

Volver al [[00-Índice.md]]. Anterior: [[03-Ciclo de vida.md]].

## 4.1. Concepto y tipo

Un prototipo es un sistema auxiliar que permite probar soluciones parciales antes de disponer del producto definitivo. Puede consistir en un modelo de la interfaz o en un programa que implementa parte de la funcionalidad. Se emplea cuando los objetivos generales están definidos pero los requisitos concretos requieren validación. Los prototipos pueden ser desechables o evolutivos; en este proyecto se adopta un prototipo evolutivo, conservado como base de las versiones posteriores.

## 4.2. Descripción de la V1 entregada

La versión entregada corresponde al primer registro guardado en el repositorio. Es una aplicación Android desarrollada en Kotlin con Jetpack Compose, compilable y ejecutable en dispositivo o emulador.

La pantalla de inicio es Novedades. Una barra superior indica el nombre de la sección activa y una barra inferior muestra las cinco opciones: Novedades, Mapa, Álbum, Experiencias y Perfil, con la seleccionada resaltada. La navegación se gestiona mediante un grafo con Novedades como destino inicial y evita acumular pantallas duplicadas.

Las cinco secciones muestran su propio nombre centrado como marcador de posición. No contienen todavía noticias, mapa con calles, leyendas en el álbum, juegos ni opciones de usuario. La estructura y el título de cada pantalla permiten verificar el funcionamiento de la navegación.

El proyecto incluye un archivo con los datos de las treinta leyendas (identificador, nombre, categoría y texto) que no se muestran en esta versión. No están implementados el escáner de códigos, el desbloqueo de leyendas, el menú lateral, el mapa con geolocalización, los minijuegos ni los formularios. Las dependencias añadidas son la librería de navegación y la de iconos; no se han solicitado permisos de cámara. El tema visual corresponde al de la plantilla inicial.

## 4.3. Representación gráfica

La vista del prototipo se representa mediante un rectángulo alargado que simula el terminal. En la parte superior se sitúa una franja con el título de la pantalla activa; en la zona central, el texto centrado correspondiente al marcador de posición; en la inferior, una franja con cinco iconos, uno por sección, con el de la pantalla actual destacado. Del icono de cada sección parte una línea hacia el nombre de la pantalla que abre.

El esquema de navegación se representa con cinco nodos (Novedades, Mapa, Álbum, Experiencias y Perfil) unidos desde la barra inferior, con Novedades marcado como punto de partida.

A continuación se presenta una propuesta de diseño de las cinco pantallas principales. Es una aproximación visual del contenido previsto para el Sprint 2, no una representación definitiva de la interfaz.

![[pantallasIntermodular.png]]

**Figura 2. Propuesta de diseño de pantallas para el Sprint 2.**

## 4.4. Presentación del prototipo

El prototipo se entrega junto con la documentación. Se presenta mediante el código alojado en el repositorio, capturas de las cinco pantallas cuando la aplicación puede ejecutarse y el esbozo descrito. Corresponde al primer objetivo específico: estructura y navegación completas con los datos de las treinta leyendas. Las demás funcionalidades quedan previstas para iteraciones posteriores.

---

Siguiente: [[05-Herramientas CASE.md]]
