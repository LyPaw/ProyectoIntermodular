---
tags:
  - ml-jaen
  - documentacion
  - diseno
---

# 2. Diseño

Volver al [[00-Índice.md]]. Anterior: [[01-Análisis.md]].

## 2.1. Introducción

El diseño determina cómo se resuelve el problema planteado en el análisis. Comprende cuatro actividades: diseño de datos, arquitectónico, de interfaz y procedimental. El diseño procedimental pasa por tres etapas: análisis del problema, diseño lógico y diseño físico. El primero describe entradas y salidas; el segundo especifica el funcionamiento sin depender de un lenguaje; el tercero lo traslada a Kotlin.

La aplicación se divide en módulos independientes para facilitar su comprensión, prueba y mantenimiento.

## 2.2. Diseño lógico

Cada función se especifica indicando el tipo del resultado, su nombre, los parámetros, las declaraciones locales, las acciones y el valor devuelto. Para las entradas se consideran tipo, formato y rango; para las salidas, tipo, formato y precisión.

La función principal es `desbloquearLeyenda`. Recibe como entrada un código de texto leído por la cámara y devuelve un valor booleano. Como efectos secundarios, registra la leyenda como desbloqueada, añade la insignia al álbum y muestra la historia completa.

## 2.3. Diseño físico y arquitectura

La aplicación se desarrolla para Android en Kotlin con Jetpack Compose. La navegación se gestiona mediante Navigation Compose con rutas para las cinco secciones y rutas parametrizadas para el detalle de leyenda y el juego. Los datos se organizan en un repositorio que contiene las treinta leyendas; el estado de desbloqueo se mantiene en un objeto independiente y las experiencias disponen de su propio modelo de vista.

La arquitectura sigue el patrón MVVM: la interfaz muestra el estado, el modelo de vista lo conserva y el repositorio suministra los datos. Esta separación permite cambiar el origen de los datos sin modificar las pantallas.

Los módulos son: navegación, pantallas, datos, estado, experiencias e interfaz común. Cada uno realiza una única responsabilidad.

## 2.4. Descomposición modular, cohesión y acoplamiento

Una descomposición adecuada permite dividir el sistema de forma sistemática, reutilizar componentes, entender cada módulo por separado, limitar el efecto de los cambios y aislar los errores. La cohesión mide si un módulo realiza una sola tarea; el acoplamiento mide el grado de conexión entre módulos. El objetivo es la máxima cohesión y el mínimo acoplamiento.

En M&L Jaén, los módulos de datos, navegación y estado presentan cohesión funcional. El módulo de experiencias agrupa elementos relacionados y tiene cohesión lógica. La comunicación entre módulos se realiza mediante datos simples, como el identificador de una leyenda, por lo que el acoplamiento es de datos. La cámara y el mapa introducen acoplamiento externo, pero están aislados en sus respectivos módulos.

## 2.5. Técnicas descriptivas

Se emplean dos técnicas. El pseudocódigo utiliza estructuras secuenciales, condicionales e iterativas con palabras clave como Inicio, Fin, Si, Si-no y Fin_si. El diagrama de flujo de control representa el inicio y el fin con óvalos, las acciones con rectángulos, las decisiones con rombos y el orden con flechas.

## 2.6. Ejemplo aplicado: `desbloquearLeyenda(codigo)`

El pseudocódigo es el siguiente:

```text
Booleano desbloquearLeyenda(codigo)
[declaraciones locales]
    idLeyenda <- 0
Inicio
    idLeyenda <- buscarLeyendaPorCodigo(codigo)
    Si idLeyenda = 0 entonces
        mostrarAviso("Código no válido")
        Devolver falso
    Fin_si
    Si estaDesbloqueada(idLeyenda) entonces
        mostrarAviso("Leyenda ya desbloqueada")
        Devolver verdadero
    Fin_si
    añadirDesbloqueada(idLeyenda)
    añadirInsignia(idLeyenda)
    mostrarHistoriaCompleta(idLeyenda)
    Devolver verdadero
fin_función
```

La entrada es una cadena de texto; la salida es booleana. El diagrama de flujo correspondiente comienza en Inicio, continúa con la búsqueda de la leyenda y dos decisiones: validez del código y estado de desbloqueo. Las ramas convergen en un aviso o en la secuencia «añadir leyenda, añadir insignia, mostrar historia», y terminan con el valor devuelto y Fin. No hay bucles.

**Código.** La función se implementa en Kotlin apoyándose en el repositorio de leyendas y en el objeto que gestiona el estado de desbloqueo. La lectura del código con la cámara se incorpora en un sprint posterior.

**Prueba.** Se comprueban tres casos: código válido, código inválido y código correspondiente a una leyenda ya desbloqueada. Los resultados esperados son desbloqueo con insignia, aviso de error y aviso de estado existente, respectivamente.

**Integración.** Se verifica que el desbloqueo actualiza el álbum, que la insignia aparece en su posición y que la navegación sigue funcionando después de la operación.

**Operación.** En uso real, el visitante escanea el código, consulta la historia completa y comprueba que la insignia ha pasado a su caja.

---

Siguiente: [[03-Ciclo de vida.md]]
