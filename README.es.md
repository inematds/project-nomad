# Project NOMAD (fork de INEMA)

[![Project NOMAD: el conocimiento del mundo sigue contigo](guia/assets/banner-es.jpg)](https://inematds.github.io/project-nomad/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

> Fork de INEMA de [Project NOMAD](https://github.com/Crosstalk-Solutions/project-nomad), de Crosstalk Solutions (Apache 2.0). El código no fue modificado; la guía en portugués/inglés/español está en `guia/`. El README original completo (en inglés) es [README.md](README.md).

## Qué es

¿Y si se cae internet, o estás donde no llega? Project NOMAD es un servidor de conocimiento y educación que corre en tu propia computadora y funciona sin internet. Lo instalas en Linux (Debian o Ubuntu) y lo abres en el navegador: Wikipedia y libros sin conexión, cursos de Khan Academy, mapas, un chat con IA local, notas y herramientas de datos. Solo necesitas internet para instalar y para descargar el contenido que quieras guardar.

## Cuánto cuesta

La guía y el programa son gratuitos, sin suscripción ni cobro por uso: la IA corre en tu computadora. Solo pagas la máquina, la electricidad y el internet. Si vas a comprar o armar una computadora, la guía de hardware del sitio oficial (projectnomad.us/hardware) muestra ejemplos por rango de precio.

- **🧠 IA:** El chat, los títulos de las conversaciones y la búsqueda en tus documentos usan IA local. No gasta ningún plan, solo memoria, procesador y tarjeta gráfica.
- **⚙️ Programa, sin IA:** El panel, Wikipedia y libros sin conexión, cursos, mapas, notas y herramientas de datos corren en tu computadora, sin gastar IA.
- **🔌 Servicio externo:** Solo para descargar y actualizar: GitHub, Kiwix, mapas, datos de medicamentos y lista de modelos. El código no pide ninguna clave de pago para eso.

## Qué incluye el kit

Este kit te ayuda a armar en tu computadora una biblioteca con libros, cursos, mapas y chat con IA que sigue funcionando cuando se cae internet. Para eso, recibes lo siguiente:

**Lo que usas en el navegador**

- **[Panel y asistente de inicio](admin/inertia/pages/easy-setup/index.tsx)**: reúne todo en una pantalla y te guía en la primera configuración, con la elección de herramientas, mapas y contenidos.
- **[Biblioteca sin conexión](collections/kiwix-categories.json)**: descarga Wikipedia, libros y guías de medicina, supervivencia y reparaciones para leer sin internet; las colecciones están en inglés.
- **[Chat con IA y tus documentos](admin/inertia/pages/chat.tsx)**: conversa con una IA que corre en tu computadora y busca respuestas en los archivos que subes; pide una máquina más potente.
- **[Mapas sin conexión](admin/inertia/pages/maps.tsx)**: muestra en el navegador los mapas de las regiones que descargaste antes y guarda marcadores en los lugares que elijas.
- **[Consulta de medicamentos](admin/inertia/pages/drug-reference/index.tsx)**: busca prospectos oficiales de Estados Unidos por nombre o síntoma, en inglés; es información y no reemplaza al médico.
- **[Catálogo de aplicaciones](admin/inertia/pages/supply-depot.tsx)**: instala desde el panel cursos, notas, herramientas de datos y de PDF, lector de libros, gestor de contraseñas y más.
- **[Prueba de rendimiento](admin/inertia/pages/settings/benchmark.tsx)**: mide el procesador, la memoria, el disco y la IA de tu computadora y muestra un puntaje.

**Lo que viene incluido**

- **[Instalador para Linux](install/install_nomad.sh)**: instala el sistema en Debian o Ubuntu desde la terminal; necesita internet y contraseña de administrador.
- **[Scripts de mantenimiento](install)**: inician, detienen, actualizan o eliminan el sistema; la eliminación pide confirmación antes de borrar.
- **[Actualizaciones automáticas](admin/inertia/pages/settings/update.tsx)**: actualizan el sistema, las aplicaciones y los contenidos cuando hay internet; vienen desactivadas y tú decides si las activas.
- **[Manual dentro del sistema](admin/docs)**: explica en inglés los primeros pasos, las aplicaciones, las actualizaciones y las dudas comunes.
- **[Pruebas del código](admin/tests)**: revisan partes del sistema y la calidad de las búsquedas de la IA; sirven a quien quiere modificar el código.

## 📖 Guía de uso

Guía completa (resumen + paso a paso): **https://inematds.github.io/project-nomad/guia/es/**

🎬 Video: próximamente.

Sitio oficial: https://www.projectnomad.us
