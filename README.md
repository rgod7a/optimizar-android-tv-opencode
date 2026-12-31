# Optimización de Mi TV Stick / Android TV (1-2 GB RAM) — Guía reproducible

Guía práctica, **documentada a partir de una sesión real**, para dejar un Xiaomi Mi TV Stick (u otro TV Box/TV Stick con Android TV / Google TV) más rápido, limpio y con una interfaz minimalista tipo “Apple TV”, **sin root** y **sin riesgo de brickeo**.

> **Proyecto/ejemplo real:** Xiaomi Mi TV Stick (modelo `MiTV-AESP0`, `aquaman`, Android 10 / SDK 29, 1 GB RAM, IP local `192.168.0.16`).  
> **Resultado:** bloatware deshabilitado de forma reversible, animaciones a `0.5x`, Projectivy Launcher como pantalla principal y launcher original deshabilitado para liberar RAM. Respaldo de paquetes en `respaldo_paquetes.txt`.

---

## 1) Descripción y advertencia de seguridad

### ¿Qué hace esta guía?
- **Limpieza reversible de bloatware**: deshabilita apps preinstaladas (Xiaomi/Google/terceros) para el usuario actual, sin borrarlas del sistema.
- **Aceleración del sistema**: reduce animaciones y carga en segundo plano (muy útil en equipos con **1 GB o 2 GB de RAM**).
- **Rediseño minimalista estilo Apple TV**: instala **Projectivy Launcher** como pantalla de inicio, con una interfaz limpia y ligera.
- **Sin root / sin flasheo**: todo se hace por **ADB** (Android Debug Bridge) y se puede revertir.

### Advertencia de seguridad (léelo antes)
- **No es un brick**: usamos `pm disable-user --user 0` (deshabilitar por usuario), que es **reversible**. No se borran particiones ni se modifica el bootloader.
- **No libera espacio en `/system`**: las apps del sistema siguen en la partición de sistema; lo que ganas es **RAM/CPU/batería en segundo plano y menos ruido visual**.
- **Riesgo bajo, pero real si tocas lo equivocado**: deshabilitar paquetes críticos (Play Services, Bluetooth, Ajustes, SystemUI, WebView, teclado) puede dejarte sin ajustes, sin tienda o con fallos. Por eso esta guía incluye una **lista blanca intocable** y pide **confirmación antes de modificar nada**.
- **Haz respaldo primero**: guarda siempre la lista de paquetes antes de tocar nada (`respaldo_paquetes.txt`).
- **Tu responsabilidad**: modelos y versiones varían. Revisa cada paquete antes de deshabilitarlo y aplica cambios de a poco.

---

## 2) Requisitos previos y preparación de red (incluye soluciones a errores reales)

### 2.1 Requisitos
- PC con **Windows 10/11** (esta sesión se hizo en Windows; en macOS/Linux los comandos ADB son equivalentes).
- El TV Stick/TV Box y el PC en la **misma red local** (idealmente el mismo router).
- Conocer la **IP local** del dispositivo (ej. `192.168.0.16`).
- (Opcional, recomendado) **OpenCode Desktop** u otro agente IA (Claude Code, etc.) para ejecutar el proceso de forma guiada.

### 2.2 Instalar OpenCode Desktop (gratis) y conectar un modelo
1. Descarga OpenCode Desktop desde https://opencode.ai/ e instálalo.
2. Abre OpenCode y ejecuta `/connect` para iniciar sesión / conectar un proveedor.
3. Puedes usar modelos gratuitos (según disponibilidad en OpenCode) para correr el “Prompt maestro” de la sección 3.
4. Abre la carpeta del proyecto (esta carpeta) como directorio de trabajo.

> Alternativa: usar cualquier agente que pueda ejecutar comandos en tu PC (Claude Code, etc.) con el mismo prompt.

### 2.3 Instalar ADB (Google Platform Tools) en Windows
Verificar si ya existe:

```powershell
where.exe adb
adb version
```

Si **no** está instalado, instálalo con `winget`:

```powershell
winget install --id=Google.PlatformTools -e --accept-source-agreements --accept-package-agreements
```

Ruta típica (la usada en esta sesión):

```text
C:\Users\<TU_USUARIO>\AppData\Local\Microsoft\WinGet\Packages\Google.PlatformTools_Microsoft.Winget.Source_8wekyb3d8bbwe\platform-tools\adb.exe
```

> Si `adb` no se reconoce en una terminal nueva, usa la ruta completa o agrega la carpeta `platform-tools` al `PATH`.

### 2.4 Activar Opciones de desarrollador y Depuración en el TV
En Android TV / Google TV (rutas pueden variar levemente por marca):

1. **Activar Opciones de desarrollador**:  
   `Ajustes > Preferencias del dispositivo > Información` → pulsa varias veces sobre **Compilación / Build** hasta ver “Ya eres desarrollador”.
2. **Activar Depuración USB / ADB**:  
   `Ajustes > Preferencias del dispositivo > Opciones de desarrollador > Depuración USB` → **Activar**.
3. **Obtener la IP del dispositivo**:  
   `Ajustes > Red e Internet > (tu red Wi-Fi) > Estado` → anota la IP (ej. `192.168.0.16`).

> **Nota (Android TV / Xiaomi):** en muchos dispositivos Android TV (incluido el Mi TV Stick) al activar la depuración ADB el daemon escucha por red y el **puerto `5555` queda accesible por Wi‑Fi** (no siempre en todos los modelos/firmwares). Si tu equipo **no** expone el puerto 5555 por red, verás “timeout” aunque la IP responda: en ese caso hay que abrir `tcpip 5555` una vez (ver solución de problemas abajo).

### 2.5 Solución de problemas de conexión (errores reales)

#### Síntoma A — `ping` falla / `adb connect` da timeout (10060)
Ejemplo real:

```text
cannot connect to 192.168.0.16:5555: ... no respondió adecuadamente ... (10060)
Test-NetConnection ... PingSucceeded: False  TcpTestSucceeded: False
```

**Causas más comunes (confirmadas en esta sesión):**
- **Repetidor Wi‑Fi (`_EXT`) o red distinta**: la PC conectada por Ethernet al router y el TV al repetidor (o viceversa) pueden quedar en segmentos donde el cliente no ve al otro. Incluso ambos por Wi‑Fi pero a redes distintas (principal vs `_EXT`) falla.
- **Aislamiento de clientes / AP Isolation** en el router o repetidor: impide que dos dispositivos Wi‑Fi se hablen entre sí.
- **IP cambió por DHCP**: el TV ya no está en la IP que creías.
- **TV apagado/en suspensión** o en otra red.

**Cómo se resolvió (lo que funcionó):**
1. Desconectar el cable Ethernet / evitar el repetidor.
2. Conectar **la laptop y el Mi TV Stick por Wi‑Fi a la MISMA red principal del router** (la misma SSID, sin `_EXT`).
3. Confirmar la IP actual del TV en `Ajustes > Red e Internet`.
4. Verificar conectividad y luego conectar:

```powershell
Test-Connection -ComputerName 192.168.0.16 -Count 2
adb connect 192.168.0.16:5555
```

#### Síntoma B — `ping` responde pero `adb connect` da timeout en 5555
- La red está bien, pero **el puerto 5555 no está abierto** en el TV.
- Soluciones:
  - **Opción recomendada (sin cable, desde el TV):** instala “Remote ADB Shell” (o similar) en el TV, conéctate a `127.0.0.1`, acepta la huella RSA en pantalla y ejecuta:
    ```sh
    setprop service.adb.tcp.port 5555
    stop adbd
    start adbd
    ```
    Luego reintenta `adb connect <IP>:5555` desde la PC.
  - **Opción con cable OTG (datos):** conecta el TV al PC por USB/OTG, acepta la depuración y ejecuta:
    ```powershell
    adb devices
    adb tcpip 5555
    adb connect <IP>:5555
    ```

#### Síntoma C — `failed to authenticate` / `unauthorized`
Ejemplo real:

```text
failed to authenticate to 192.168.0.16:5555
192.168.0.16:5555      unauthorized
```

**Esto es normal la primera vez.** Significa que la PC llegó al TV pero falta autorizar la clave RSA:
1. **Mira la pantalla del TV**: aparecerá “¿Permitir depuración USB?” / “Allow USB debugging?”.
2. Marca **“Permitir siempre desde este equipo”** y acepta.
3. Verifica:

```powershell
adb devices -l
```

Debe mostrar `device` (no `unauthorized`).

---

## 3) Modo Agente IA (Prompt maestro)

Copia y pega el siguiente bloque en OpenCode / Claude Code (con el directorio de trabajo en esta carpeta). Reemplaza la IP si es necesario. La IA debe **pedir confirmación antes de modificar nada**.

```text
Tengo un TV Stick/TV Box con Android TV conectado en la IP 192.168.0.16 (ajusta la IP si es distinta). Trabaja en esta carpeta.

Objetivo: optimizar el dispositivo sin root y de forma reversible (limpieza de bloatware, animaciones 0.5x, Projectivy Launcher).

Reglas de seguridad (obligatorias):
- NO modifiques nada sin mi confirmación explícita en cada fase.
- Antes de cambiar nada, haz un respaldo: `adb shell pm list packages > respaldo_paquetes.txt` en esta carpeta.
- Usa SOLO `pm disable-user --user 0` (reversible). NUNCA uses uninstall/pm uninstall para paquetes de sistema.
- NO toques la lista blanca: com.android.vending (Play Store), com.google.android.gms, com.google.android.gsf, com.android.bluetooth, com.mi.bluetooth (o BT del fabricante), com.android.tv.settings, com.android.settings.intelligence, com.android.systemui, WebView, teclado, y los overlays/ajustes del fabricante necesarios.
- No deshabilites el launcher original hasta que yo confirme que Projectivy funciona con el botón Home.

Pasos:
1) Verifica si ADB está instalado en Windows; si no, instálalo con winget (Google.PlatformTools). Muestra la versión.
2) Conéctate con `adb connect <IP>:5555`. Si sale `unauthorized`, avísame para mirar la pantalla del TV y aceptar la huella RSA; luego confirma con `adb devices -l`.
3) Guarda respaldo de paquetes en `respaldo_paquetes.txt` y muéstrame un resumen (modelo, Android, cantidad de paquetes, animaciones actuales, paquetes ya deshabilitados).
4) Analiza paquetes y PROPÓN una lista segura para deshabilitar (separa: bloat Xiaomi/fabricante, bloat Google/Android TV, opcionales de terceros). Pregúntame cuáles conservar. Pídeme confirmación antes de aplicar.
5) Tras mi confirmación, aplica: disable-user de los paquetes aprobados + animaciones a 0.5x (window/transition/animator). Muestra el resultado de cada comando.
6) Descarga el APK oficial más reciente de Projectivy Launcher desde GitHub (spocky/miproja1/releases), instálalo por ADB y lánzalo. Avísame para configurarlo en la TV y ponerlo como predeterminado con el botón Home.
7) Solo cuando yo confirme que Projectivy quedó como Home, deshabilita `com.google.android.tvlauncher` (o el launcher original del equipo) y ejecuta `adb disconnect`. Dame los comandos de reversión.
```

---

## 4) Ejecución manual paso a paso (comandos exactos)

> Reemplaza `<IP>` por la IP de tu dispositivo (ej. `192.168.0.16`). En PowerShell, si `adb` no está en el PATH, usa la ruta completa al `adb.exe`.

### Paso 1 — Conexión, autorización RSA y respaldo (obligatorio)

```powershell
# 1. Verificar ADB
adb version

# 2. (Opcional) comprobar que el TV responde en la red
Test-Connection -ComputerName <IP> -Count 2

# 3. Conectar por ADB (Wi-Fi, puerto 5555)
adb connect <IP>:5555

# 4. Ver estado (si aparece "unauthorized", MIRA LA PANTALLA DEL TV y acepta la huella RSA)
adb devices -l

# 5. Respaldo OBLIGATORIO de paquetes (en esta carpeta)
adb -s <IP>:5555 shell pm list packages > respaldo_paquetes.txt
```

**Qué debes ver:**
- `connected to <IP>:5555` (o `already connected`).
- `adb devices -l` → `<IP>:5555  device ...` (estado `device`, no `unauthorized`).
- Archivo `respaldo_paquetes.txt` creado.

Comandos útiles de diagnóstico (solo lectura):

```powershell
adb -s <IP>:5555 shell getprop ro.product.model
adb -s <IP>:5555 shell getprop ro.product.device
adb -s <IP>:5555 shell getprop ro.build.version.release
adb -s <IP>:5555 shell settings get global window_animation_scale
adb -s <IP>:5555 shell settings get global transition_animation_scale
adb -s <IP>:5555 shell settings get global animator_duration_scale
adb -s <IP>:5555 shell pm list packages -d
```

### Paso 2 — Lista blanca de seguridad (NO tocar)

Estos paquetes son **críticos** para el funcionamiento/recuperación del equipo. **No los deshabilites**:

| Categoría | Paquete (ejemplo) | Motivo |
|---|---|---|
| Tienda | `com.android.vending` | Google Play Store |
| Servicios Google | `com.google.android.gms`, `com.google.android.gsf` | Base de Google/Android TV |
| Bluetooth | `com.android.bluetooth`, `com.mi.bluetooth` (fabricante) | Mandos y periféricos |
| Ajustes | `com.android.tv.settings`, `com.android.settings.intelligence` | Configuración del sistema |
| UI del sistema | `com.android.systemui` | Barra/overlay del sistema |
| WebView | `com.google.android.webview` | Render web de muchas apps |
| Teclado | `com.google.android.inputmethod.latin` | Entrada de texto |
| Overlays/soporte TV | `com.droidlogic.*`, `com.droidlogic.droidtvsettingsoverlay` (según equipo) | Ajustes/hardware específicos |
| Launcher (temporal) | `com.google.android.tvlauncher` | **Mantener hasta confirmar** que Projectivy es el Home |
| Red/seguridad base | `com.android.networkstack.*`, `com.google.android.permissioncontroller`, `com.android.providers.*` | Conectividad/permisos/datos |

> Regla práctica: si no estás 100% seguro de qué hace un paquete, **no lo deshabilites**.

### Paso 3 — Deshabilitación reversible (`pm disable-user --user 0`)

#### ¿Por qué `disable-user` y no `uninstall`?
- `pm disable-user --user 0 <paquete>` **deshabilita** el paquete para el usuario principal (user 0). Es **reversible** al instante con `pm enable`.
- No requiere root y no borra la app del sistema (`/system`), por lo que **no libera espacio de almacenamiento del sistema** (y eso es bueno: evita romper dependencias).
- `pm uninstall -k --user 0` también puede quitar apps para el usuario en algunos casos, pero `disable-user` es más explícito y fácil de auditar/revertir. **Nunca** uses comandos destructivos sobre particiones.

**Plantilla:**

```powershell
adb -s <IP>:5555 shell pm disable-user --user 0 <paquete>
# Revertir:
adb -s <IP>:5555 shell pm enable <paquete>
```

#### 3.A Bloatware genérico de Google / Android TV (bajo riesgo)
Candidatos seguros típicos (confirma según tu equipo):

| Paquete | Qué es | Nota |
|---|---|---|
| `com.google.android.tvrecommendations` | Recomendaciones en Home | Consume RAM; seguro si usas otro launcher |
| `com.google.android.feedback` | Feedback | Bloat |
| `com.google.android.tv.bugreportsender` | Reportes de bugs | Bloat |
| `com.google.android.onetimeinitializer` | Inicializador único | Resto de setup |
| `com.google.android.tungsten.setupwraith` | Setup | Resto de setup |
| `com.google.android.backdrop` | Screensaver/fondos | Opcional |
| `com.android.dreams.basic` | Screensaver básico | Opcional |

#### 3.B Bloatware específico de Xiaomi / Mi TV (ejemplo real MiTV-AESP0)
Aplicado en esta sesión (confirmado `disabled-user`):

| Paquete | Qué es | Nota |
|---|---|---|
| `com.miui.tv.analytics` | Analítica Xiaomi | Privacidad/RAM |
| `com.xiaomi.statistic` | Telemetría | Privacidad/RAM |
| `com.xiaomi.mitv.updateservice` | OTAs de Xiaomi | Evita updates automáticos |
| `com.mitv.download.service` | Descargas Mi TV | Usado por updates |
| `com.xm.webcontent` | Contenido web Xiaomi | Bloat |
| `com.mitv.tvhome.michannel` | Canal Mi | Bloat |
| `com.mitv.tvhome.mitvplus` | Mi TV+ | Bloat |
| `com.xiaomi.android.tvsetup.partnercustomizer` | Resto de setup | Bloat |
| `android.autoinstalls.config.xiaomi.mibox3` | Auto-installs | Bloat |
| `android.autoinstalls.config.xioami.mibox3` | Auto-installs (duplicado/typo) | Bloat |
| `com.xiaomo.tv.milegal` | Legal/avisos | Bloat |

> En otros fabricantes (TCL, Chromecast/Google TV, Philips, onn, etc.) busca paquetes del fabricante con nombres similares (`analytics`, `statistic`, `setup`, `recommend`, `promo`) y valídalos antes.

#### 3.C Asistente de voz / búsqueda (opcional, mayor ahorro de RAM)
| Paquete | Qué es | Trade-off |
|---|---|---|
| `com.google.android.katniss` | Google Assistant / búsqueda por voz | **Ahorra RAM notable en 1 GB**, pero pierdes voz/Assistant |

#### 3.D Apps preinstaladas de terceros (preguntar al usuario cuáles conservar)
Ejemplos (deshabilitar **solo** las que NO uses):

| Paquete | App |
|---|---|
| `com.amazon.amazonvideo.livingroom` | Prime Video |
| `com.netflix.ninja` | Netflix |
| `com.spotify.tv.android` | Spotify |
| `com.google.android.youtube.tvmusic` | YouTube Music |
| `com.google.android.videos` | Google Play Movies |
| `com.google.android.play.games` | Play Games |
| `com.google.android.apps.tachyon` | Google Duo/Meet |
| `com.refuelgames.rally` | Juego demo |

**Ejemplo real ejecutado (manteniendo Netflix, Spotify y YouTube Music):**

```powershell
$adb = "adb"   # o la ruta completa a adb.exe
$s = "<IP>:5555"
$pkgs = @(
  "com.miui.tv.analytics","com.xiaomi.statistic","com.xiaomi.mitv.updateservice",
  "com.mitv.download.service","com.xm.webcontent","com.mitv.tvhome.michannel",
  "com.mitv.tvhome.mitvplus","com.xiaomi.android.tvsetup.partnercustomizer",
  "android.autoinstalls.config.xiaomi.mibox3","android.autoinstalls.config.xioami.mibox3",
  "com.xiaomo.tv.milegal",
  "com.google.android.tvrecommendations","com.google.android.feedback",
  "com.google.android.tv.bugreportsender","com.google.android.onetimeinitializer",
  "com.google.android.tungsten.setupwraith","com.google.android.backdrop","com.android.dreams.basic",
  "com.google.android.katniss",
  "com.amazon.amazonvideo.livingroom","com.google.android.videos","com.google.android.play.games",
  "com.refuelgames.rally","com.google.android.apps.tachyon"
)
foreach ($p in $pkgs) { & $adb -s $s shell pm disable-user --user 0 $p }
```

### Paso 4 — Aceleración de animaciones a 0.5x

```powershell
adb -s <IP>:5555 shell settings put global window_animation_scale 0.5
adb -s <IP>:5555 shell settings put global transition_animation_scale 0.5
adb -s <IP>:5555 shell settings put global animator_duration_scale 0.5

# Verificar
adb -s <IP>:5555 shell settings get global window_animation_scale
adb -s <IP>:5555 shell settings get global transition_animation_scale
adb -s <IP>:5555 shell settings get global animator_duration_scale
```

Valores esperados: `0.5` / `0.5` / `0.5`. (Puedes usar `0` para desactivar, pero `0.5` se siente más natural.)

### Paso 5 — Projectivy Launcher (APK oficial), accesibilidad, Home y deshabilitar launcher original

#### 5.1 Descargar e instalar el APK oficial
Fuente oficial: https://github.com/spocky/miproja1/releases (Projectivy Launcher).

Ejemplo real (v4.74):

```powershell
# Descargar (ejemplo con PowerShell)
$apk = "$PWD\ProjectivyLauncher-4.74-c101-xda-release.apk"
Invoke-WebRequest -Uri "https://github.com/spocky/miproja1/releases/download/4.74/ProjectivyLauncher-4.74-c101-xda-release.apk" -OutFile $apk -UseBasicParsing

# Instalar en el TV
adb -s <IP>:5555 install -r $apk
```

Salida esperada: `Performing Streamed Install` / `Success`.

#### 5.2 Lanzar Projectivy y configurarlo
```powershell
adb -s <IP>:5555 shell monkey -p com.spocky.projengmenu -c android.intent.category.LEANBACK_LAUNCHER 1
```

En la **pantalla del TV**:
1. Completa el asistente inicial de Projectivy.
2. Pulsa el botón **Home** del control remoto.
3. Cuando Android pregunte qué launcher usar, elige **Projectivy Launcher** y selecciona **“Siempre / Always”**.
4. Comprueba que al pulsar Home vuelva a abrir Projectivy.

#### 5.3 Activar el servicio de Accesibilidad por ADB (si Projectivy lo solicita)
Projectivy puede pedir un “servicio de accesibilidad” para detectar el botón Home / comportamientos del launcher. Puedes habilitarlo desde el TV (Ajustes > Accesibilidad) o por ADB.

> **Precaución:** el ajuste `enabled_accessibility_services` puede contener otros servicios. El comando siguiente **establece** el servicio de Projectivy; si ya tienes otros servicios de accesibilidad activos, añádelos separados por `:` en lugar de reemplazarlos.

```powershell
# Habilitar el servicio de accesibilidad de Projectivy (ajusta el nombre si tu versión difiere)
adb -s <IP>:5555 shell settings put secure enabled_accessibility_services com.spocky.projengmenu/.ProjectivyAccessibilityService

# Asegurar que la accesibilidad esté activada
adb -s <IP>:5555 shell settings put secure accessibility_enabled 1

# Verificar
adb -s <IP>:5555 shell settings get secure enabled_accessibility_services
```

Luego vuelve a probar el botón **Home** en el TV.

#### 5.4 (Solo cuando confirmes que Home funciona) Deshabilitar el launcher original
Esto libera RAM, pero hazlo **solo después** de confirmar que Projectivy abre con Home:

```powershell
adb -s <IP>:5555 shell pm disable-user --user 0 com.google.android.tvlauncher
```

Salida esperada: `Package com.google.android.tvlauncher new state: disabled-user`.

> **No lo hagas antes** de tener Projectivy como predeterminado. Si lo deshabilitas antes y no hay otro launcher activo, podrías quedarte sin Home (se recupera por ADB con `pm enable`).

---

## 5) Guía de personalización estética (look “Apple TV” minimalista)

Objetivo: interfaz limpia, oscura, con poco ruido visual y bajo consumo de RAM.

Dentro de **Projectivy Launcher** (menú de ajustes del launcher):

- **Diseño general**
  - Usa un fondo sobrio (oscuro/gris) o un wallpaper estático minimalista; evita fondos animados.
  - Desactiva widgets/paneles que no uses.
- **Filas y contenido**
  - Oculta filas innecesarias (recomendaciones, promociones, “continuar viendo” si no lo usas).
  - Deja solo: *Favoritos/Apps* y quizá 1 fila de entradas esenciales.
  - Ordena las apps manualmente (Netflix/YouTube/Spotify primero, por ejemplo).
- **Tarjetas e iconos**
  - Prefiere **tarjetas redondeadas** y tamaño mediano/grande (menos elementos en pantalla = lectura más rápida).
  - Activa un **brillo/sombra suave** en la selección (efecto “focus” limpio), sin animaciones exageradas.
- **Tipografía**
  - Selecciona una fuente **sans-serif** limpia (estilo sistema/neutra). Evita fuentes decorativas.
  - Reduce textos secundarios si la opción existe.
- **Rendimiento (importante en 1 GB RAM)**
  - **Desactiva vistas previas / previews / trailers** en el launcher si están disponibles.
  - Desactiva animaciones extra del launcher o déjalas mínimas.
  - Mantén pocos iconos por fila.
- **Accesibilidad/Comportamiento**
  - Configura el botón **Home** para abrir Projectivy (y verifica que el servicio de accesibilidad esté activo).

Resultado esperado: un Home rápido, con foco claro, pocas distracciones y menos carga que el launcher stock.

---

## 6) Cierre seguro y comandos de reversión

### 6.1 Desconectar ADB y apagar la depuración
```powershell
adb disconnect <IP>:5555
adb devices -l
```

En el TV (recomendado cuando termines):
- `Ajustes > Preferencias del dispositivo > Opciones de desarrollador > Depuración USB` → **Desactivar**.
- (Opcional) Desactivar Opciones de desarrollador si no las necesitas.

### 6.2 Revertir cualquier cambio (comandos)

**Rehabilitar una app/paquete:**
```powershell
adb connect <IP>:5555
adb -s <IP>:5555 shell pm enable <paquete>
```

**Rehabilitar el launcher original (si lo deshabilitaste):**
```powershell
adb -s <IP>:5555 shell pm enable com.google.android.tvlauncher
```

**Rehabilitar Google Assistant (katniss):**
```powershell
adb -s <IP>:5555 shell pm enable com.google.android.katniss
```

**Restaurar animaciones por defecto (1.0):**
```powershell
adb -s <IP>:5555 shell settings put global window_animation_scale 1.0
adb -s <IP>:5555 shell settings put global transition_animation_scale 1.0
adb -s <IP>:5555 shell settings put global animator_duration_scale 1.0
```

**Restaurar desde el respaldo (manual):** abre `respaldo_paquetes.txt` y revisa los paquetes originales. Para un paquete que deshabilitaste por error, ejecuta `pm enable <paquete>`.

**Listar paquetes deshabilitados (para auditar):**
```powershell
adb -s <IP>:5555 shell pm list packages -d
```

**Desinstalar Projectivy (si quieres volver atrás):**
```powershell
adb -s <IP>:5555 uninstall com.spocky.projengmenu
```

---

## Archivos de este proyecto

- `README.md` — esta guía.
- `respaldo_paquetes.txt` — respaldo real de paquetes del dispositivo (generado con `pm list packages`).
- `ProjectivyLauncher-4.74-c101-xda-release.apk` — APK descargado desde la release oficial (si se conservó).

## Notas de compatibilidad

- Probado en **Mi TV Stick (MiTV-AESP0, Android TV 10, 1 GB RAM)**.
- Los nombres de paquetes cambian entre marcas/modelos/versions (Google TV, Chromecast, TCL, onn, Fire OS no es Android TV puro, etc.). **Valida antes de deshabilitar**.
- La meta es seguridad y reversibilidad: ante la duda, **no deshabilites**.