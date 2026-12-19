# Ruta de aprendizaje de Flutter

Una ruta en español para aprender a crear apps móviles con Flutter, desde cero hasta publicar en las tiendas. Está pensada para quien empieza a programar o viene de otro lenguaje.

La ruta tiene cinco módulos en orden. Cada uno dice qué vas a saber hacer al terminarlo, cuánto tiempo calcular, qué recursos usar y qué práctica hacer para comprobarlo.

Casi todos los recursos oficiales de Flutter y Dart están en inglés. Cuando hay una buena opción en español, aparece en la tabla del módulo.

## Contenido

0. [Fundamentos de programación](#0-fundamentos-de-programación)
1. [Dart](#1-dart)
2. [Primeros pasos con Flutter](#2-primeros-pasos-con-flutter)
3. [Apps reales: estado, datos y pruebas](#3-apps-reales-estado-datos-y-pruebas)
4. [Publicar en las tiendas](#4-publicar-en-las-tiendas)

[Cómo usar esta ruta](#cómo-usar-esta-ruta) · [Contribuir](#contribuir) · [Licencia](#licencia)

## 0. Fundamentos de programación

Si ya programas en cualquier lenguaje, salta al módulo 1.

**Al terminar sabrás:** escribir programas pequeños con variables, condiciones, ciclos y funciones, y modelar datos con clases y objetos.

**Tiempo estimado:** 20 a 30 horas.

**Temas:** variables y tipos de datos, control de flujo, funciones, programación orientada a objetos.

| Recurso | Tipo | Idioma | Costo | Por qué |
| --- | --- | --- | --- | --- |
| [Curso de programación, Yoney Gallardo](https://www.youtube.com/watch?v=7TKY-jksHRQ) | Video | Español | Gratis | Cubre la lógica básica sin atarse a un lenguaje. |
| [Programación orientada a objetos, TodoCode](https://www.youtube.com/playlist?list=PLQxX2eiEaqbwNP20GMMCjRslRq2lOLWlg) | Lista de videos | Español | Gratis | Clases, herencia y encapsulamiento, que usarás en cada widget. Los ejemplos son en Java, pero los conceptos son los mismos en Dart. |
| [Metodología de la programación, McGraw-Hill (capítulo)](https://www.mheducation.es/bcv/guide/capitulo/8448150414.pdf) | Libro (PDF) | Español | Gratis | Referencia escrita para repasar algoritmos. |

**Práctica:** un programa que pida una lista de gastos, calcule el total y el promedio, y avise si alguno supera un límite. Sale bien si usa al menos una función y una clase `Gasto`.

## 1. Dart

Flutter se escribe en Dart. Este módulo es corto si ya conoces un lenguaje con clases, como Java, Kotlin, Swift o C#.

**Al terminar sabrás:** escribir y ejecutar programas en Dart, usar null safety, colecciones, clases y código asíncrono con `async` y `await`.

**Tiempo estimado:** 8 a 12 horas.

**Temas:** sintaxis y tipos, null safety, colecciones, clases y mixins, funciones de orden superior, `Future`, `async`/`await` y `Stream`.

| Recurso | Tipo | Idioma | Costo | Por qué |
| --- | --- | --- | --- | --- |
| [Tutorial de Dart](https://dart.dev/learn/tutorial) | Tutorial interactivo | Inglés | Gratis | El punto de partida oficial; construyes una app de terminal paso a paso. |
| [DartPad](https://dartpad.dev) | Editor en el navegador | Inglés | Gratis | Prueba código sin instalar nada. |
| [Entender null safety](https://dart.dev/null-safety/understanding-null-safety) | Documentación | Inglés | Gratis | Es el concepto que más confunde al llegar a Dart. |
| [Programación asíncrona](https://dart.dev/libraries/async/async-await) | Documentación | Inglés | Gratis | Toda app que lee datos de internet lo necesita. |

**Práctica:** reescribe en Dart el programa de gastos del módulo 0 y agrega una función asíncrona que simule cargar los gastos con `Future.delayed`. Sale bien si compila sin advertencias de null safety.

## 2. Primeros pasos con Flutter

**Al terminar sabrás:** instalar Flutter, crear un proyecto, construir pantallas con widgets, responder a toques del usuario y moverte entre pantallas.

**Tiempo estimado:** 15 a 20 horas.

**Temas:** instalación, estructura de un proyecto, widgets sin estado y con estado, layout y restricciones, interactividad, navegación, Material Design y lineamientos de iOS.

| Recurso | Tipo | Idioma | Costo | Por qué |
| --- | --- | --- | --- | --- |
| [Ruta oficial de Dart y Flutter](https://docs.flutter.dev/learn/pathway) | Tutorial guiado | Inglés | Gratis | Instalación, tres apps pequeñas y videos de cómo funciona Flutter por dentro. |
| [Tu primera app de Flutter](https://codelabs.developers.google.com/codelabs/flutter-codelab-first) | Codelab | Inglés | Gratis | Una app completa con estado y navegación, guiada paso a paso. |
| [Construir layouts](https://docs.flutter.dev/ui/layout) y [entender las restricciones](https://docs.flutter.dev/ui/layout/constraints) | Documentación | Inglés | Gratis | Explican por qué un widget no ocupa el espacio que esperabas. |
| [Navegación y rutas](https://docs.flutter.dev/ui/navigation) | Documentación | Inglés | Gratis | Cuándo basta `Navigator` y cuándo conviene `go_router`. |
| [Flutter, móvil: de cero a experto, Fernando Herrera](https://www.udemy.com/course/flutter-cero-a-experto/) | Curso | Español | De pago (opcional) | Alternativa en español que cubre los módulos 1 a 4, con go_router, Riverpod y BLoC. |

**Práctica:** una app de dos pantallas: una lista de tareas y el detalle de cada tarea. Sale bien si puedes agregar una tarea, marcarla como hecha y volver a la lista sin perder el cambio.

## 3. Apps reales: estado, datos y pruebas

**Al terminar sabrás:** manejar el estado de una app que crece, leer datos de una API, guardarlos en el dispositivo, organizar el código en capas, escribir pruebas y revisar la accesibilidad.

**Tiempo estimado:** 25 a 35 horas.

**Temas:** gestión de estado, peticiones HTTP y JSON, persistencia local, arquitectura de apps, pruebas unitarias, de widgets y de integración, accesibilidad, paquetes de pub.dev.

| Recurso | Tipo | Idioma | Costo | Por qué |
| --- | --- | --- | --- | --- |
| [Gestión de estado](https://docs.flutter.dev/data-and-backend/state-mgmt/intro) | Documentación | Inglés | Gratis | Explica el enfoque declarativo antes de elegir un paquete. |
| [Obtener datos de internet](https://docs.flutter.dev/cookbook/networking/fetch-data) | Receta | Inglés | Gratis | Petición, conversión de JSON y manejo de errores en un ejemplo corto. |
| [Guardar datos clave-valor](https://docs.flutter.dev/cookbook/persistence/key-value) y [elegir una base de datos](https://docs.flutter.dev/data-and-backend/persistence/choose-a-database) | Receta y guía | Inglés | Gratis | De `shared_preferences` a bases de datos locales y en la nube. |
| [Arquitectura de apps](https://docs.flutter.dev/app-architecture) | Guía | Inglés | Gratis | La arquitectura recomendada por el equipo de Flutter (MVVM). |
| [Pruebas](https://docs.flutter.dev/testing/overview) | Documentación | Inglés | Gratis | Los tres tipos de prueba y cuándo usar cada uno. |
| [Accesibilidad](https://docs.flutter.dev/ui/accessibility) | Documentación | Inglés | Gratis | Lectores de pantalla, contraste y tamaño de texto. |
| [Flutter desde cero, Darwin Morocho](https://www.udemy.com/course/flutter-desde-cero-darwin-morocho/) | Curso | Español | De pago (opcional) | Profundiza en arquitectura limpia en español. |

**Práctica:** amplía la app de tareas para que las guarde en el dispositivo y cargue una lista inicial desde una API pública. Sale bien si las tareas siguen ahí al cerrar y abrir la app, y si tiene al menos una prueba de widget que pase.

## 4. Publicar en las tiendas

**Al terminar sabrás:** preparar una versión de lanzamiento, firmarla y enviarla a Google Play y a la App Store.

**Tiempo estimado:** 6 a 10 horas, más los días de revisión de cada tienda.

**Temas:** íconos y nombre de la app, versiones, cuentas de desarrollador, firma y certificados, generar el archivo de carga, revisión de la tienda.

| Recurso | Tipo | Idioma | Costo | Por qué |
| --- | --- | --- | --- | --- |
| [Publicar en Android](https://docs.flutter.dev/deployment/android) | Guía | Inglés | Gratis | Firma, app bundle y envío a Google Play, paso a paso. |
| [Publicar en iOS](https://docs.flutter.dev/deployment/ios) | Guía | Inglés | Gratis | Xcode, certificados y App Store Connect. |
| [Lineamientos de revisión de la App Store](https://developer.apple.com/app-store/review/guidelines/) | Referencia | Inglés | Gratis | Lo que Apple rechaza; conviene leerlo antes de enviar. |
| [Haz estas 3 cosas antes de subir tu app a la Play Store, AristiDevs](https://youtu.be/f02ZOf76qwk) | Video | Español | Gratis | Errores comunes antes del primer envío. |
| [Cómo subir una app a la App Store, Actualízatec](https://www.youtube.com/watch?v=IlWkfCy3I9I) | Video | Español | Gratis | El proceso de Apple explicado en español. |

**Práctica:** publica la app de tareas en una prueba interna de Google Play o en TestFlight. Sale bien si alguien más la instala desde la tienda.

Las cuentas de desarrollador cuestan. Google Play cobra un pago único y Apple una cuota anual.

## Cómo usar esta ruta

- Sigue los módulos en orden. Si ya dominas un tema, lee la línea «Al terminar sabrás» y, si la cumples, pasa al siguiente.
- Haz la práctica de cada módulo antes de avanzar. Es la forma de saber que aprendiste.
- Para llevar tu avance, haz un fork del repositorio y marca esta lista:
  - [ ] 0. Fundamentos de programación
  - [ ] 1. Dart
  - [ ] 2. Primeros pasos con Flutter
  - [ ] 3. Apps reales
  - [ ] 4. Publicar en las tiendas
- Los tiempos son aproximados y suponen unas 5 a 8 horas por semana.

También publico videos de Flutter en mi canal de YouTube: [@jamiglidev](https://www.youtube.com/@jamiglidev).

## Contribuir

Si encuentras un enlace roto, un recurso mejor o un error, abre un issue o un pull request. Las pautas están en [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

MIT. Consulta [LICENSE](LICENSE).

---

Última revisión de enlaces: diciembre de 2026.
