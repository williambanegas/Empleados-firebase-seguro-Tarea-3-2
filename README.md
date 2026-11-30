# Empleados Firebase Seguro — Tarea 3.2

Aplicación Android en **Java** basada en el CRUD de empleados de la Tarea 3.1, aislada en un repositorio y proyecto Firebase propios (`empleados-seguro-3-2`) e implementando autenticación, reglas de seguridad en Realtime Database, notificaciones push con FCM y monitoreo de fallos con Crashlytics.

## Resumen de lo implementado

* **Aislamiento de proyecto y repositorio:**
  * Se creó el repositorio `Empleados-firebase-seguro-Tarea-3-2` (`Tarea_3_2_Firebase`) y el proyecto independiente `empleados-seguro-3-2` en Firebase Console.
  * Se actualizó `app/google-services.json` con el `project_id` y `firebase_url` (`https://empleados-seguro-3-2-default-rtdb.firebaseio.com`) correspondientes al nuevo entorno.
* **Autenticación (Firebase Authentication):**
  * Se habilitó el proveedor **Correo electrónico / contraseña** en Firebase Console.
  * Se implementaron flujos de registro, inicio y cierre de sesión, protección del acceso al CRUD cuando no hay sesión activa y registro del `uid` del usuario creador en cada empleado.
* **Reglas de seguridad de Realtime Database:**
  * Se eliminó el acceso abierto en la raíz (`.read: false`, `.write: false`).
  * Se restringió la lectura a usuarios autenticados (`auth != null`) y la escritura/modificación/eliminación al propietario del registro (`auth.uid`).
  * Se añadieron validaciones con `.validate` para exigir `nombre` de texto no vacío (máx. 60 caracteres), `correo` válido y `salario` numérico mayor que `0`, verificando casos permitidos y denegados en el Rules Playground.
* **Notificaciones push (Firebase Cloud Messaging):**
  * Se configuró `firebase-messaging` y un servicio extendiendo `FirebaseMessagingService` para recibir notificaciones y gestionar tokens.
  * Se solicitó el permiso `POST_NOTIFICATIONS` en Android 13+ (API 33+), se almacenó el token del dispositivo en `usuarios/{uid}` y se probó el envío desde la consola de Firebase.
* **Monitoreo de fallos (Firebase Crashlytics):**
  * Se agregaron el plugin y la dependencia de Crashlytics.
  * Se registró el `uid` del usuario (sin almacenar correo ni contraseña), logs personalizados y errores no fatales con `recordException()`, además de validar un fallo de prueba en la consola de Firebase.
