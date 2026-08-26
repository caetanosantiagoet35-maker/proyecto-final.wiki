# PAWFUTBOL

## Propuesta de Tema

**Materia:** Laboratorio y Programación – 5.º Año

**Nombre del proyecto:** PawFutbol

## Integrantes

- Santiago Caetano Sanchez
- Tomas Suarez Safdie
- Tiziano Castrovinci Recepter

# 1. INTRODUCCIÓN

## 1.1 Objetivo

El objetivo del presente Trabajo Final consiste en diseñar y desarrollar un videojuego de fútbol arcade denominado PawFutbol, inspirado en los tradicionales juegos de fútbol de cabezones, incorporando mecánicas modernas que aporten una experiencia de juego más dinámica, entretenida y rejugable.

El proyecto buscará combinar la simplicidad característica de este género con nuevos elementos, como poderes especiales, personajes originales, diferentes modos de juego y un sistema de progresión que incentive al jugador a continuar jugando. De esta manera, se pretende ofrecer una experiencia accesible para cualquier usuario, sin perder el desafío y la competitividad propios de un videojuego deportivo.

El juego permitirá disputar partidos locales para uno o dos jugadores, ya sea enfrentándose entre sí o contra la inteligencia artificial. Durante cada encuentro, los jugadores controlarán personajes de estilo caricaturesco que podrán desplazarse, saltar, rematar el balón y utilizar habilidades especiales que modificarán temporalmente el desarrollo del partido, generando situaciones impredecibles y estrategias variadas.

Asimismo, el videojuego contará con distintos escenarios, un sistema de selección de personajes, estadísticas de rendimiento, torneos y varios niveles de dificultad para adaptarse a diferentes tipos de jugadores.

El desarrollo se realizará utilizando el lenguaje de programación Java, aplicando los principios de la Programación Orientada a Objetos, con el propósito de construir un sistema modular, organizado y fácilmente escalable.

## 1.2 Alcance

El alcance del proyecto comprende el desarrollo completo de un videojuego de fútbol arcade que abarque todas las etapas de interacción con el usuario, desde el ingreso al menú principal hasta la finalización de cada encuentro y la presentación de los resultados obtenidos.

El sistema incluirá todas las funcionalidades necesarias para ofrecer una experiencia de juego completa, organizada y de fácil utilización.

Entre las principales funcionalidades previstas se encuentran:

- Menú principal.
- Configuración del juego.
- Selección de personajes y estadios.
- Sistema de partidos, control de goles, cronómetro y marcador de resultados.
- Poderes especiales y animaciones.
- Música y efectos de sonido.
- Estadísticas de rendimiento.
- Modo jugador contra computadora, con niveles de dificultad: Fácil, Medio, Difícil y Experto.
- Modo jugador contra jugador.
- Torneos y modo carrera.
- Pantallas de victoria y derrota.
- Módulo de gestión legal de activos: incorporación de un sistema de registro de autorizaciones para el uso de imagen de terceros, específicamente para la caracterización del personal docente.

El diseño priorizará la claridad visual y la facilidad de uso, procurando que tanto jugadores principiantes como experimentados puedan comprender el funcionamiento del sistema desde el primer momento.

Los personajes presentarán diferentes características relacionadas con aspectos como velocidad, fuerza, capacidad de salto y habilidades especiales. Las especificaciones particulares de cada uno serán definidas durante la etapa de diseño, procurando mantener un equilibrio competitivo.

El proyecto estará orientado exclusivamente al juego local, por lo que no incluirá funcionalidades de juego en línea ni conexión con servidores externos.

# 2. DESCRIPCIÓN DE LA PROPUESTA

La propuesta consiste en desarrollar un videojuego de fútbol arcade caracterizado por partidos rápidos, dinámicos y de fácil aprendizaje, en los cuales los jugadores controlarán personajes de estilo cabezón dentro de diferentes escenarios.

A diferencia de los juegos tradicionales del género, PawFutbol incorporará un sistema de poderes especiales que permitirá modificar temporalmente el desarrollo del encuentro, añadiendo un fuerte componente estratégico.

Entre estos poderes se encuentran:

- Incrementos temporales de velocidad.
- Disparos potenciados.
- Escudos defensivos.
- Congelamiento del rival.
- Teletransportación.
- Súper saltos.

## 2.1 Investigación e Inspiración Visual

Antes de comenzar el desarrollo se realizará una etapa de investigación sobre videojuegos pertenecientes al género de fútbol arcade, analizando mecánicas de juego, sistemas de físicas, interfaces gráficas, controles y estilos visuales.

Esta investigación permitirá identificar buenas prácticas de diseño y utilizarlas como referencia para construir una propuesta original.

### Fuente principal de inspiración

**Dvadi (dvadi.com):**

Constituye la referencia central y directa para la dinámica de juego en dos dimensiones (2D), el tamaño macrocefálico de los avatares (personajes cabezones), el comportamiento físico del balón ante los impactos y la estructura simplificada de los arcos en una perspectiva lateral.

## 2.2 Integración del Personal Docente como Personajes Jugables

Como elemento diferenciador, de identidad institucional y con el fin de generar un vínculo de afinidad con los usuarios, el plantel de personajes seleccionables estará integrado por representaciones caricaturizadas de los profesores de la institución escolar.

Cada docente contará con un diseño visual propio de estilo cartoon y una hoja de atributos balanceada, considerando fuerza, velocidad y salto, basada en sus características o materias dictadas, además de una habilidad especial única orientada a la jugabilidad arcade.

## 2.3 Aspectos Legales y Autorización de Imagen

Dado que el videojuego utilizará la identidad y el nombre de personas reales, específicamente los profesores, el proyecto contempla de manera obligatoria la confección y firma de un documento formal de Autorización de Uso de Imagen.

Este formulario será entregado a cada docente antes del inicio de la etapa de ilustración y diseño de sprites.

En dicha documentación se detallará que el uso de su imagen será de carácter estrictamente educativo, sin fines de lucro, circunscrito al ámbito de la entrega del Trabajo Final para la materia Laboratorio y Programación de 5.º Año.

Ningún personaje basado en un miembro del personal será integrado al código final sin su respectivo consentimiento firmado por escrito.

# 3. APORTES TÉCNICOS Y PEDAGÓGICOS

El principal aporte del proyecto será combinar las mecánicas clásicas de los videojuegos de fútbol arcade con un conjunto de funcionalidades modernas que incrementen la variedad, la estrategia y la rejugabilidad de cada partida.

Entre las principales contribuciones del proyecto se destacan:

- Incorporación de personajes originales basados en el cuerpo docente de la institución, con habilidades especiales y atributos personalizados.
- Sistema de poderes estratégicos que modifica el desarrollo de los encuentros.
- Viabilidad legal mediante el desarrollo e implementación de un protocolo de autorización formal de derechos de imagen para fines pedagógicos.
- Múltiples modos de juego: torneos, modo carrera, jugador contra jugador y jugador contra inteligencia artificial adaptable.
- Registro de estadísticas de rendimiento e interfaz gráfica intuitiva.
- Aplicación de Programación Orientada a Objetos para lograr un desarrollo modular, organizado en módulos independientes de personajes, partidos, escenarios, poderes e interfaz gráfica, facilitando el mantenimiento y la escalabilidad del sistema.

# 4. APROBACIÓN

La presente propuesta deja constancia de la aceptación del tema para el Trabajo Final de Laboratorio y Programación.

**Firma:** __________________________

**Aclaración:** ______________________

**Fecha:** __________________________