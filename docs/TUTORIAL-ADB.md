# Guía paso a paso: Activar el Optimizador ADB en Meta Quest (sin PC)

> **Solo tienes que hacer este emparejamiento UNA única vez**, directamente desde tus gafas Meta Quest (sin cables ni ordenador).  
> Si además activas **«Inhabilitar tiempo de espera de autorización adb»** en el paso 8, el permiso no caducará con el paso de los días.

---

## Paso 1 — Abrir el asistente del Optimizador
Abre GiraQuest, entra en la pestaña **Optimizador** (en la barra inferior) y pulsa el botón **«Configurar motor»** arriba a la derecha.

![Paso 1 — Abrir asistente](tutorial/01-abrir-asistente.jpg)

---

## Paso 2 — Conceder ventana flotante y abrir Ajustes
Dentro del asistente verás dos pasos iniciales:
1. Si el **Paso 1** aparece como *Pendiente*, pulsa **«Conceder ventana flotante»** y activa el permiso para **GiraQuest** *(esto permite mostrar el aviso flotante al aplicar perfiles y la caja flotante para escribir el código sin salir de Ajustes)*.
2. En el **Paso 2**, pulsa **«Abrir emparejamiento y Ajustes»**.

![Paso 2 — Ventana flotante y acceso a Ajustes](tutorial/02-asistente-pasos-1-y-2.jpg)

---

## Paso 3 — Entrar en Ajustes de Android
Si Meta Quest te abre primero la ficha de *Información de la aplicación* en lugar de ir directo a Ajustes, simplemente pulsa **«Abrir»**.

![Paso 3 — Pulsar Abrir en Ajustes](tutorial/03-pulsar-abrir-ajustes.jpg)

---

## Paso 4 — Ir a «Información sobre las gafas»
En la pantalla principal de Ajustes de Android, baja hasta el final y pulsa **«Información sobre las gafas»**.  
*(Fíjate también en la opción **«Sistema»**, justo encima, porque volverás ahí en el paso 6).*

![Paso 4 — Ajustes e Información sobre las gafas](tutorial/04-ajustes-info-y-sistema.jpg)

---

## Paso 5 y 6 — Activar las Opciones para desarrolladores
1. Baja hasta el final de *Información sobre las gafas* y toca **7 veces seguidas** sobre **«Número de compilación»** hasta que aparezca el mensaje *«¡Ya eres desarrollador!»*.
2. Pulsa la flecha **`←`** (arriba a la izquierda) para volver a Ajustes y entra ahora en **«Sistema»**.

![Paso 5 — Número de compilación 7 veces](tutorial/05-numero-compilacion-7-veces.jpg)

---

## Paso 7 — Abrir «Opciones para desarrolladores»
Dentro de **Sistema**, baja hasta la parte inferior y pulsa **«Opciones para desarrolladores»**.

![Paso 7 — Sistema y Opciones para desarrolladores](tutorial/06-sistema-opciones-desarrollador.jpg)

---

## Paso 8 y 9 — Activar Depuración inalámbrica y evitar que caduque
1. Activa el interruptor **«Depuración inalámbrica»**.
2. *(Muy recomendado)* Activa también **«Inhabilitar tiempo de espera de autorización adb»** para que Quest no revoque la autorización tras varios días o reinicios.
3. Ahora pulsa **encima del TEXTO «Depuración inalámbrica»** (no solo en el interruptor) para entrar en su menú interno.

![Paso 8 y 9 — Depuración inalámbrica y espera ADB](tutorial/07-depuracion-inalambrica-y-adb.jpg)

---

## Paso 10 — Generar el código de emparejamiento
Dentro del menú de *Depuración inalámbrica*, pulsa **«Emparejar dispositivo con código de sincronización»**.

![Paso 10 — Emparejar con código de sincronización](tutorial/08-emparejar-con-codigo.jpg)

---

## Paso 11 y 12 — Introducir el código de 6 dígitos en GiraQuest
1. **No cierres** la ventanita emergente con el código de 6 dígitos (en el ejemplo: `454347`). Si la cierras, el código deja de ser válido.
   - **Truco:** si al volver a GiraQuest se cerrara la ventana del código, pulsa el botón **«Caja flotante»** dentro del asistente *antes* de abrir Ajustes; así tendrás una ventanita flotante encima de Ajustes para escribir el código sin cambiar de pantalla.
2. Escribe los **6 dígitos** en **«Código 6 dígitos»** y pulsa **«Emparejar»**.

![Paso 11 y 12 — Introducir código y emparejar](tutorial/09-introducir-codigo-y-emparejar.jpg)

---

## ¡Listo! ¿Qué puedes hacer ahora?

<img src="images/mascot-help.png" alt="GiraQuest ayuda" width="180" align="right" />

- **Perfiles por juego:** crea perfiles con resolución, Hz, CPU, GPU, FFR, AppSW, DRS y nitidez a medida, con 4 ranuras rápidas (`#1`–`#4`) por juego.
- **Autodetección al abrir cualquier juego:** activa el servicio de accesibilidad desde el propio Optimizador para que, incluso al abrir un juego desde el menú de Meta Quest, se aplique su perfil automáticamente con **notificación flotante en el visor y confirmación por voz** — y al salir del juego, GiraQuest limpia los ajustes para no afectar al resto del sistema.
- **Problemas frecuentes:**
  - *«ADB local no conectado» tras reiniciar las gafas:* vuelve a activar **Depuración inalámbrica** en Opciones para desarrolladores (el permiso ya quedó guardado si activaste *Inhabilitar tiempo de espera*).
  - *No sale la notificación flotante sobre los juegos:* comprueba que **Mostrar sobre otras apps** (ventana flotante) esté concedido para GiraQuest.
