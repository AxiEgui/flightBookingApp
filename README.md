# ✈️ Flight Booking App - Academic Project

> **Nota:** Este es un proyecto académico desarrollado para la asignatura de **Ingeniería de Software**. Su objetivo principal es demostrar la comprensión e implementación de patrones de diseño de software y arquitectura.

Una aplicación de escritorio construida en **Java** que simula un sistema de búsqueda y reserva de vuelos. El proyecto fue diseñado para poner en práctica la separación de responsabilidades utilizando una **arquitectura clásica de 3 capas**.

## 🏗️ Arquitectura del Proyecto

El código fuente está estructurado en tres capas bien diferenciadas:

*   **`presentation` (Capa de Presentación):** Interfaz gráfica de usuario (GUI) desarrollada utilizando **Java Swing**. Gestiona la interacción con el usuario y la captura de datos (origen, destino, fechas, tipo de asiento).
*   **`businessLogic` (Capa de Lógica de Negocio):** Contiene el controlador central (`FlightManager`). Se encarga de procesar las búsquedas de vuelos y gestionar la lógica de las reservas. *(Nota: En esta versión inicial, los datos de los vuelos están simulados en memoria y no persisten en una base de datos real).*
*   **`domain` (Capa de Dominio):** Contiene el modelo de datos de la aplicación. Entidades como `Flight` y `ConcreteFlight` definen las estructuras de los vuelos y la disponibilidad de asientos.

## ⚙️ Tecnologías Utilizadas

*   **Lenguaje:** Java (Compatible con Java 11+)
*   **Interfaz Gráfica:** Java Swing
*   **Gestor de dependencias:** Maven

## 🚀 Cómo ejecutar el proyecto

1.  Asegúrate de tener instalado Java Development Kit (JDK) y Maven.
2.  Clona este repositorio en tu máquina local.
3.  Desde tu IDE favorito (Eclipse, IntelliJ, VSCode), importa el proyecto como un proyecto Maven.
4.  Ejecuta la clase principal ubicada en `src/main/java/presentation/FlightBooking.java`.

## 📸 Funcionalidades

*   Búsqueda de vuelos por ciudad de origen, ciudad de destino y fecha.
*   Selección de tipo de asiento: *Business*, *First Class* o *Tourist*.
*   Simulación de reserva descontando los asientos disponibles en tiempo real durante la sesión.

---
*Desarrollado como parte de las prácticas universitarias de Ingeniería de Software.*
