# 🎉 DYLOO con Fiesta - App Móvil (v2.0)

Aplicación nativa para Android desarrollada en Kotlin y Jetpack Compose para la cotización y reserva de paquetes de cabina 360° LED para eventos.

## 🚀 Novedades en la Versión 2.0
* **Animaciones y transiciones (Jetpack Compose):**
  * Expansión y contracción suave de tarjetas en el catálogo de paquetes.
  * Borde resaltado y efecto elástico al seleccionar un paquete.
  * Transición fluida entre pantallas con `Crossfade`.
* **Notificaciones locales de Android:**
  * Canal de notificaciones y manejo de permiso `POST_NOTIFICATIONS` para Android 13+.
  * Aviso automático en la barra de notificaciones al confirmar una reserva, con acceso directo de regreso a la app.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** Kotlin
* **UI Framework:** Jetpack Compose (Material Design 3)
* **Entorno:** Android Studio

## 🧪 Cómo probar las mejoras
1. **Animaciones:** En *Catálogo Cabinas 360*, toca cualquier tarjeta para desplegar sus detalles y presiona *Ver disponibilidad*.
2. **Notificaciones:** Selecciona una fecha disponible, llena los datos del cliente en *Resumen del Evento*, presiona *Abonar Anticipo Seguro* y desliza la barra superior del dispositivo para ver la confirmación.
