---
tags:
  - ml-jaen
  - documentacion
  - analisis
---

# 1. Análisis

Volver al [[00-Índice.md]].

## 1.1. Requisitos funcionales

Los requisitos funcionales describen las acciones que el sistema debe realizar. Se agrupan en cinco apartados:

**Hardware y software.** No se requiere infraestructura corporativa. El desarrollo se realiza en un ordenador con Android Studio y la ejecución en un dispositivo Android o en el emulador incluido en el entorno.

**Recursos humanos.** El trabajo lo desempeña un único desarrollador, que asume los roles de análisis, diseño, programación, pruebas e implantación. El cliente prioriza las funcionalidades y valida cada entrega; los usuarios beta participan en la fase de pruebas.

**Bases de datos.** La versión actual no emplea un gestor externo. Las treinta leyendas se almacenan en un archivo interno del proyecto. Se prevé incorporar un servicio en la nube en una fase posterior para ampliar la capacidad de datos.

**Documentación.** Se elabora una memoria en formato PDF y Markdown. Incluye casos de uso, diseño, plan de pruebas y manual de usuario.

**Procedimientos.** Las operaciones principales son la instalación de la aplicación, la lectura de códigos, el desbloqueo de leyendas, la consulta del álbum y de novedades, la visualización del mapa y el acceso a las experiencias.

Las funciones que debe cubrir la aplicación son: mostrar novedades, consultar el álbum de leyendas, escanear códigos, desbloquear leyendas y obtener insignias, acceder a experiencias temáticas, consultar el mapa de puntos y configurar las opciones de usuario.

## 1.2. Requisitos no funcionales

- **Rendimiento:** las pantallas cargan sin retrasos y el escáner responde en pocos segundos, incluso con conexión limitada.
- **Disponibilidad:** la función principal opera sin internet, al mantenerse los datos dentro de la aplicación.
- **Usabilidad:** la interfaz se comprende sin instrucciones previas; se verifica con cinco usuarios, exigiendo al menos cuatro casos correctos.
- **Escalabilidad:** no se contemplan varios usuarios simultáneos en la fase actual, pero la estructura admite aumentar el número de leyendas y códigos.
- **Extensibilidad:** los datos y las pantallas están separados, de modo que se pueden añadir leyendas, insignias, idiomas o juegos sin modificar el resto del sistema.
- **Seguridad:** se solicitan únicamente los permisos de cámara y ubicación; no se almacenan datos personales mientras no existan cuentas.
- **Mantenibilidad:** el código usa nombres significativos, está organizado en módulos y se controla con Git.
- **Portabilidad:** la aplicación funciona en dispositivos Android con distintos tamaños de pantalla y versiones del sistema.
- **Confiabilidad:** el código escaneado desbloquea siempre la leyenda correspondiente y la insignia aparece en el álbum.
- **Interoperatividad:** se prevé la integración futura con servicios de mapas y la posibilidad de compartir insignias.

## 1.3. Casos de uso

Los actores del sistema son el visitante, que escanea códigos y consulta el contenido; el administrador de contenido, que introduce leyendas, publica novedades y decide la ubicación de los códigos; y los sistemas externos, formados por la cámara, el GPS y el servicio de mapas.

Los casos de uso principales son: escanear un código, desbloquear una leyenda, consultar el álbum de insignias, consultar novedades, consultar el mapa, acceder a experiencias y configurar el perfil. El administrador dispone además de casos de publicación de novedades, alta de leyendas, generación de códigos y colocación de puntos en el mapa.

El caso escanear un código requiere permiso de cámara. El usuario apunta al código, la aplicación lo decodifica y comprueba su validez. Si es válido, desbloquea la leyenda, añade la insignia y muestra la historia completa; en caso contrario, muestra un aviso. El caso desbloquear una leyenda está incluido dentro del anterior, ya que siempre se ejecuta como parte del escaneo. Consultar el álbum permite ver el estado de las treinta leyendas y acceder al detalle de cada una. Acceder a experiencias no exige desbloqueo previo.

El diagrama de casos de uso se organiza con los actores fuera del límite del sistema y los casos en su interior, unidos por líneas de asociación. La relación entre escanear y desbloquear se representa como «incluye».

![[casosUso.png]]

**Figura 1. Diagrama de casos de uso de M&L Jaén.**

---

Siguiente: [[02-Diseño.md]]
