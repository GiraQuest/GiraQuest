![GiraQuest](giraquest-banner.png)

# GiraQuest

**Instala apps y optimiza tus Meta Quest 2, Quest 3, Quest 3S y Quest Pro — todo desde las propias gafas, sin PC.**  
*(Install apps and optimize your Meta Quest 2, 3, 3S & Pro — standalone on the headset, no PC needed.)*

> **[Descargar última versión (v0.1.54)](https://github.com/GiraQuest/GiraQuest/releases/latest)** · **[Ir al Tutorial ADB paso a paso](#-tutorial-r%C3%A1pido-activar-el-optimizador-adb-sin-pc)** · **[English summary](#-english-summary)**

---

## Trailer

[![Ver el tráiler de GiraQuest](https://img.youtube.com/vi/ca0cfp7k2qA/hqdefault.jpg)](https://youtube.com/shorts/ca0cfp7k2qA)

---

## ✨ Novedades destacadas en v0.1.54

<img src="docs/images/mascot-fly.png" alt="GiraQuest Mascot" width="190" align="right" />

### 🎨 Nueva estética y logotipo
- Rediseño visual de la aplicación con **nueva mascota e identidad gráfica de GiraQuest** (logotipo, banner y pantallas renovadas).

### ⚡ Nueva pestaña: Optimizador Quest (sin PC)
Ajusta el rendimiento y la calidad visual de cada juego directamente desde el visor, con compatibilidad nativa para **Meta Quest 2, Meta Quest 3, Meta Quest 3S y Meta Quest Pro**:
- **Perfiles por juego con 4 ranuras rápidas (`#1`–`#4`):** guarda distintas configuraciones por título (por ejemplo: *Calidad*, *120 Hz*, *Batería*) y cámbialas con un toque.
- **8 parámetros de ajuste con guía integrada (`? Guía`):**
  - **Res (Resolución):** escala el renderizado por encima o por debajo de la resolución nativa.
  - **Hz (Refresco):** fuerza `72`, `80`, `90` o `120 Hz`.
  - **CPU / GPU:** ajusta el nivel de frecuencia de procesador y gráfica.
  - **FFR (Fixed Foveated Rendering):** reduce el detalle en los bordes de la lente (`Off / Low / Med / High / Top` y modo dinámico) para ganar FPS.
  - **AppSW (Application SpaceWarp):** interpolación de fotogramas para duplicar la fluidez percibida en juegos exigentes.
  - **DRS (Dynamic Resolution Scaling):** ajuste dinámico de resolución para evitar tirones.
  - **Nitidez (Edge Sharpening):** filtro de nitidez (`Off / Normal / Calidad`) para mejorar la claridad de imagen.
- **Autodetección inteligente dentro y fuera de GiraQuest:**
  - Al lanzar un juego configurado *(tanto desde GiraQuest como desde el menú normal de Quest)*, GiraQuest aplica su perfil automáticamente, muestra una **notificación emergente flotante en el visor** con los parámetros activos y reproduce un **aviso de voz**.
  - Al cerrar o salir del juego, **restablece automáticamente las propiedades** para no dejar cambios residuales en otros juegos o en el menú.
- **Ajustes globales del sistema y utilidades:**
  - Control rápido de **OVR Metrics Tool** (comprobar estado, abrir o instalar desde la tienda).
  - Pausa rápida del **Guardian** y control del **sensor de proximidad**.
  - **Captura de vídeo avanzada** (ojo de captura, resolución, FPS y bitrate en Mbps).
  - **Asistente y terminal ADB inalámbrico integrado** (emparejamiento en 1 minuto desde las propias gafas, sin ordenador).

---

## 📦 Qué hace GiraQuest (Instalador y Gestor todo en uno)

- **Instalación directa de APK** desde las propias gafas con diálogo de confirmación y espacio libre estimado.
- **Colocación automática de carpetas OBB / datos** (`Android/obb` y `Android/data`) sin necesidad de PC ni cables.
- **Explorador de archivos integrado:** navega, copia, mueve, renombra y borra archivos (con soporte para almacenamiento y permisos Quest).
- **Gestor de descargas y extracción 7z nativo** con barra de progreso y reanudación.
- **Lista de apps instaladas** con origen, estado de OBB, desinstalación y aviso de **actualizaciones disponibles**.
- **Repositorios opcionales (versión limpia `NoRepo`):** la app viene vacía por defecto; puedes añadir tus propios repositorios manualmente desde *Biblioteca* o *Ajustes* (URL de `repo.json`, JSON o espejo compatible).
- **20 idiomas disponibles:** Español, Inglés, Árabe, Alemán, Francés, Hindi, Indonesio, Italiano, Japonés, Coreano, Neerlandés, Polaco, Portugués, Ruso, Tailandés, Turco, Ucraniano, Vietnamita, Chino simplificado y Chino tradicional.

---

## 📲 Instalación rápida

1. Descarga **`GiraQuest-NoRepo-Optimizer-0.1.54.apk`** desde [Releases](https://github.com/GiraQuest/GiraQuest/releases/latest).
2. Instálala en tus Meta Quest *(requiere Modo Desarrollador activado)*.
3. Abre **GiraQuest** y concede los permisos iniciales que solicita en el asistente de bienvenida (*Acceso a todos los archivos*, *Instalar apps desconocidas* y *Notificaciones*).
4. *(Opcional)* Si quieres usar el **Optimizador**, sigue el tutorial ilustrado de abajo **una sola vez**.

---

## 🛠️ Tutorial rápido: Activar el Optimizador ADB (sin PC)

> Solo tienes que hacer este emparejamiento **una única vez** desde tus gafas. Si activas *Inhabilitar tiempo de espera de autorización adb*, el permiso no caduca.  
> *(También disponible como guía independiente en [`docs/TUTORIAL-ADB.md`](docs/TUTORIAL-ADB.md)).*

### Paso 1 — Abrir el asistente
Entra en la pestaña **Optimizador** (abajo) y pulsa **«Configurar motor»** arriba a la derecha.

![Paso 1 — Abrir asistente](docs/tutorial/01-abrir-asistente.jpg)

---

### Paso 2 — Ventana flotante y acceso a Ajustes
1. Si el **Paso 1** sale *Pendiente*, pulsa **«Conceder ventana flotante»** y actívalo para GiraQuest.
2. En el **Paso 2**, pulsa **«Abrir emparejamiento y Ajustes»**.

![Paso 2 — Pasos 1 y 2 del asistente](docs/tutorial/02-asistente-pasos-1-y-2.jpg)

---

### Paso 3 — Entrar en Ajustes de Android
Si Quest abre primero *Información de aplicación*, pulsa **«Abrir»**.

![Paso 3 — Pulsar Abrir](docs/tutorial/03-pulsar-abrir-ajustes.jpg)

---

### Paso 4 — Ir a «Información sobre las gafas»
Baja hasta el final de Ajustes y entra en **«Información sobre las gafas»** *(recuerda que luego volverás aquí para entrar en **«Sistema»**)*.

![Paso 4 — Ajustes e Información sobre las gafas](docs/tutorial/04-ajustes-info-y-sistema.jpg)

---

### Paso 5 y 6 — Activar Opciones para desarrolladores
1. Baja hasta el final y toca **7 veces seguidas** en **«Número de compilación»** hasta ver *«¡Ya eres desarrollador!»*.
2. Pulsa **`←`** arriba a la izquierda para volver a Ajustes y entra en **«Sistema»**.

![Paso 5 — Número de compilación 7 veces](docs/tutorial/05-numero-compilacion-7-veces.jpg)

---

### Paso 7 — Abrir «Opciones para desarrolladores»
Dentro de **Sistema**, baja y pulsa **«Opciones para desarrolladores»**.

![Paso 7 — Sistema y Opciones para desarrolladores](docs/tutorial/06-sistema-opciones-desarrollador.jpg)

---

### Paso 8 y 9 — Activar Depuración inalámbrica y evitar caducidad
1. Activa **«Depuración inalámbrica»**.
2. *(Recomendado)* Activa **«Inhabilitar tiempo de espera de autorización adb»** para que no caduque con los reinicios o el paso de los días.
3. Pulsa **encima del TEXTO «Depuración inalámbrica»** para abrir su menú interno.

![Paso 8 y 9 — Depuración inalámbrica y espera ADB](docs/tutorial/07-depuracion-inalambrica-y-adb.jpg)

---

### Paso 10 — Generar código de sincronización
Pulsa **«Emparejar dispositivo con código de sincronización»**.

![Paso 10 — Emparejar con código](docs/tutorial/08-emparejar-con-codigo.jpg)

---

### Paso 11 y 12 — Introducir el código de 6 dígitos en GiraQuest
1. **No cierres** la ventana con el código de 6 dígitos (ej. `454347`).  
   *(Truco: si al volver a GiraQuest se cerrara la ventana del código, pulsa **«Caja flotante»** en el asistente antes de abrir Ajustes para escribir el código en una ventanita flotante encima de Ajustes).*
2. Escribe los 6 dígitos en **«Código 6 dígitos»** y pulsa **«Emparejar»**.

![Paso 11 y 12 — Introducir código y emparejar](docs/tutorial/09-introducir-codigo-y-emparejar.jpg)

¡Listo! Desde ese momento puedes optimizar cualquier juego, activar la autodetección con notificación emergente y voz, y gestionar tus ajustes de Quest sin tocar un PC.

---

## ❓ Consejos rápidos y solución de dudas

<img src="docs/images/mascot-help.png" alt="GiraQuest ayuda" width="170" align="right" />

- **No sale el aviso flotante sobre los juegos:** asegúrate de haber concedido a GiraQuest el permiso de *Mostrar sobre otras apps* (Paso 2) y de activar el *Servicio de Accesibilidad* desde la pestaña Optimizador.
- **Al reiniciar las gafas el Optimizador pide ADB:** entra en *Ajustes → Sistema → Opciones para desarrolladores* y vuelve a activar el interruptor de *Depuración inalámbrica* (no hace falta volver a emparejar con código).
- **Cómo añadir un repositorio opcional:** abre *Biblioteca* o *Ajustes → Añadir repositorio* y pega la URL de tu `repo.json` o los datos de tu repositorio compatible.
- **Reportar un error o pedir mejoras:** abre un Issue en [GitHub Issues](https://github.com/GiraQuest/GiraQuest/issues).

---

## 🌍 English Summary

GiraQuest is a free, standalone APK/OBB installer, file manager, and **Quest Performance Optimizer** for **Meta Quest 2, 3, 3S, and Pro** — no PC required.
- **v0.1.54 highlights:** Brand-new mascot & visual redesign, full standalone **Quest Optimizer** tab (per-game profiles with `#1–#4` slots, Resolution, Hz, CPU/GPU, FFR, AppSW, DRS, Edge Sharpening, auto-detection when launching any game with floating HUD + voice cue, automatic cleanup on exit, OVR Metrics integration, Guardian/Proximity toggles, video capture settings, and built-in wireless ADB pairing wizard), plus 20 languages.
- **Free:** No payments, no ads, no account.

---

## ⚠️ Disclaimer

GiraQuest is a generic installation and optimization tool. It ships empty: no games, no content, no repositories included. Any repository you add is configured by you and is your responsibility. Only use content and sources you have the right to use, and respect copyright law in your country.
