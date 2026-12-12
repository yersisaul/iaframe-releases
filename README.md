# IaFrame: descargas

Versiones compiladas de **IaFrame**, el motor de videoanalítica en tiempo real sobre GPU NVIDIA. IaFrame funciona como nodo de
**IaFrameCore**: no tiene interfaz gráfica propia y se configura y gestiona desde la web de IaFrameCore.

- **Windows x64:** paquete en la sección [Releases](https://github.com/yersisaul/iaframe-releases/releases). Este manual explica su instalación.
- **Linux (Docker, amd64 y arm64, incluido NVIDIA DGX Spark):** imagen de contenedor. Pida a soporte el acceso y la guía de despliegue.

Cada equipo necesita una **licencia propia**, ligada a su chip TPM 2.0 (ver [§6](#6-licencia)).

## Contenido

1. [Requisitos](#1-requisitos)
2. [Descarga y verificación](#2-descarga-y-verificación)
3. [Instalación](#3-instalación)
4. [Configuración (`.env`)](#4-configuración-env)
5. [Instalar y gestionar el servicio](#5-instalar-y-gestionar-el-servicio)
6. [Licencia](#6-licencia)
7. [Comprobar que funciona](#7-comprobar-que-funciona)
8. [Actualizar a una versión nueva](#8-actualizar-a-una-versión-nueva)
9. [Desinstalar](#9-desinstalar)
10. [Problemas frecuentes](#10-problemas-frecuentes)
11. [Datos para soporte](#11-datos-para-soporte)

---

## 1. Requisitos

| Elemento | Requisito |
|---|---|
| Sistema operativo | Windows 10 u 11 (64 bits) o Windows Server 2019 o posterior |
| GPU | NVIDIA Turing o posterior: GTX 16xx, RTX 20xx, 30xx, 40xx, 50xx, serie A/L/RTX Ada/Blackwell. **No** se admiten Pascal (GTX 10xx) ni anteriores |
| Driver NVIDIA | **580 o superior** (CUDA 13) |
| TPM | TPM 2.0 activado en la BIOS/UEFI: Intel PTT, AMD fTPM o un chip TPM dedicado |
| Disco | Al menos 30 GB libres para la descarga y la instalación, más el espacio de los modelos y los datos de eventos |
| Red | Acceso al servidor de IaFrameCore y a las cámaras (RTSP/ONVIF) |
| Permisos | Una cuenta de administrador para la instalación |
| Herramientas | [7-Zip](https://www.7-zip.org/) para descomprimir el paquete |

**No se usan Docker Desktop ni WSL en Windows.** El contenedor de Linux no puede acceder al TPM de Windows ni a la red de las cámaras
para el descubrimiento ONVIF. En Windows, IaFrame se instala siempre de forma nativa, como se describe aquí.

### Comprobar los requisitos (PowerShell)

Driver y GPU: la columna **Driver Version** debe ser 580 o mayor.

```powershell
nvidia-smi
```

TPM: abra PowerShell **como administrador**. `TpmPresent` y `TpmReady` deben ser `True`.

```powershell
Get-Tpm
```

Si `TpmPresent` es `False`, active el TPM en la BIOS/UEFI. Según el fabricante puede llamarse **Intel PTT**, **AMD fTPM**,
**Security Device Support** o **TPM Device**.

Instalar 7-Zip si no lo tiene:

```powershell
winget install --id 7zip.7zip -e
```

---

## 2. Descarga y verificación

Cada versión se publica en [Releases](https://github.com/yersisaul/iaframe-releases/releases). Por su tamaño, el paquete de
Windows va dividido en varios volúmenes de 1,9 GB.

| Archivo | Qué es |
|---|---|
| `IaFrame-X.Y.Z-windows-x64.7z.001`, `.002`, `.003`… | Volúmenes del paquete. **Se necesitan todos** |
| `SHA256SUMS-windows.txt` | Huellas SHA-256 de cada volumen, para comprobar que la descarga está completa y sin alterar |
| `IaFrame-dependencias-X.Y.Z.7z.001`… | Carpeta `dependencias` (modelos de IA), **cifrada**. La contraseña la entrega soporte junto con la licencia. No va en todas las releases: use la de la release más reciente que la incluya (las notas de cada versión indican si necesita una nueva) |
| `SHA256SUMS-dependencias.txt` | Huellas SHA-256 de los volúmenes de `dependencias` |

> **¿Por qué descargar todos los volúmenes si solo se abre el `.001`?** El paquete es un único archivo comprimido partido en
> trozos. Al abrir el `.001`, 7-Zip lee los demás volúmenes automáticamente. Si falta uno, la extracción falla.

### Opción A: desde la web

En la release que quiera instalar, abra **Assets** y descargue todos los `.7z.0NN` y `SHA256SUMS-windows.txt` en **la misma
carpeta**, por ejemplo `C:\Descargas\IaFrame`.

### Opción B: con GitHub CLI

Con [GitHub CLI](https://cli.github.com/) (`winget install --id GitHub.cli -e`). No necesita cuenta:

```powershell
gh release download v4.0.1 --repo yersisaul/iaframe-releases --pattern "IaFrame-*" --pattern "SHA256SUMS-*" --dir C:\Descargas\IaFrame
```

Cambie `v4.0.1` por la versión que quiera instalar. Descarga el programa y, si la release la incluye, la carpeta `dependencias`.
Para comprobar las huellas de `dependencias`, repita el script de abajo cambiando el archivo por `SHA256SUMS-dependencias.txt`.

### Verificar la descarga

En PowerShell, desde la carpeta de descarga:

```powershell
cd C:\Descargas\IaFrame
Get-Content SHA256SUMS-windows.txt | ForEach-Object {
    $hash, $archivo = $_ -split '\s+', 2
    $real = (Get-FileHash $archivo -Algorithm SHA256).Hash.ToLower()
    if ($real -eq $hash) { "OK     $archivo" } else { "ERROR  $archivo" }
}
```

Todas las líneas deben decir `OK`. Si alguna dice `ERROR` o no se encuentra un archivo, vuelva a descargar ese volumen.

### Quitar la marca de "descargado de Internet"

Windows marca los archivos descargados, y esa marca puede provocar avisos de SmartScreen o bloquear scripts. Quítela **antes de
descomprimir**:

```powershell
Get-ChildItem C:\Descargas\IaFrame | Unblock-File
```

---

## 3. Instalación

1. **Descomprimir.** Haga clic derecho en `IaFrame-X.Y.Z-windows-x64.7z.001` → *7-Zip* → *Extraer aquí*. Se crea la carpeta
   `IaFrame-X.Y.Z`. Desde PowerShell:

   ```powershell
   & "C:\Program Files\7-Zip\7z.exe" x C:\Descargas\IaFrame\IaFrame-4.0.1-windows-x64.7z.001 -oC:\Descargas\IaFrame
   ```

2. **Copiar a la carpeta definitiva.** Copie el **contenido** de `IaFrame-X.Y.Z`, no la carpeta en sí, a `C:\IaFrame`:

   ```powershell
   New-Item -ItemType Directory -Force C:\IaFrame | Out-Null
   Copy-Item C:\Descargas\IaFrame\IaFrame-4.0.1\* C:\IaFrame -Recurse -Force
   ```

   Debe quedar así:

   ```
   C:\IaFrame\
   ├── IaFrame.exe              Programa principal (incluye ffmpeg)
   ├── _internal\               Bibliotecas del programa (no modificar)
   ├── integridad.json          Lista firmada de los archivos del programa
   ├── iaframe-licd.exe         Agente de licencia (TPM)
   └── servicio_windows.ps1     Instalación y gestión del servicio
   ```

   Puede usar otra carpeta. En ese caso, cambie `C:\IaFrame` por su ruta en todos los comandos de este manual. Evite carpetas
   sincronizadas (OneDrive) y rutas de red.

3. **Añadir la carpeta `dependencias\`.** Contiene los modelos de IA y es **imprescindible**. Viene en un archivo aparte, cifrado:
   `IaFrame-dependencias-X.Y.Z.7z.001` (ver [§2](#2-descarga-y-verificación)). Pida a soporte la contraseña, que se entrega junto con la licencia, y
   extráigala directamente en `C:\IaFrame`:

   ```powershell
   & "C:\Program Files\7-Zip\7z.exe" x C:\Descargas\IaFrame\IaFrame-dependencias-4.0.1.7z.001 -oC:\IaFrame
   ```

   7-Zip pide la contraseña y crea `C:\IaFrame\dependencias\`, con `weights\` dentro. Con el clic derecho → *7-Zip* →
   *Extraer archivos…* también funciona: elija `C:\IaFrame` como destino. La carpeta trae todos los modelos, así que el equipo **no
   necesita internet** para arrancar. Solo necesita red hacia IaFrameCore y las cámaras.

4. **Crear el archivo `.env`** con la configuración (siguiente sección).

5. **Antivirus (recomendado).** Añada `C:\IaFrame` a las exclusiones del antivirus. Sin la exclusión, el primer arranque es mucho más lento y
   algunos antivirus bloquean bibliotecas de la GPU. En Microsoft Defender, desde PowerShell como administrador:

   ```powershell
   Add-MpPreference -ExclusionPath "C:\IaFrame"
   ```

> **No modifique, añada ni borre archivos** dentro de `_internal\` ni junto a `IaFrame.exe` (salvo `.env`, `dependencias\` y los
> que el propio programa crea). IaFrame comprueba la integridad de sus archivos al arrancar y no se inicia si algo cambió
> (ver [§10](#10-problemas-frecuentes), "código 4").

---

## 4. Configuración (`.env`)

El archivo `C:\IaFrame\.env` contiene la configuración. Es un archivo de texto con una variable por línea, en formato `NOMBRE=VALOR`. Créelo con el
Bloc de notas, guárdelo con codificación UTF-8 y asegúrese de que se llame exactamente `.env`, no `.env.txt`.

Contenido mínimo:

```ini
# Dirección de IaFrameCore (la que le indique soporte o el administrador del sistema)
IAFRAME_CORE_URL=https://su-servidor-iaframecore

# Token de enrolamiento: se crea en la web de IaFrameCore (Enrolamiento y licencias de hosts).
# Solo se usa en el primer arranque, para dar de alta el equipo. Es SECRETO: no lo comparta.
IAFRAME_ENROLLMENT_TOKEN=pegue-aquí-el-token

# Puerto local de salud (para comprobar el estado del servicio)
IAFRAME_HEALTH_PORT=8765

# Transmisión de video en vivo hacia la web
SRT_ENABLED=true
```

Reglas del archivo:
- Las líneas que empiezan por `#` son comentarios. **No** escriba comentarios al final de una línea con valor.
- Use punto para los decimales: `0.5`, no `0,5`.
- Las variables que no aparecen toman su valor por defecto. Soporte puede indicarle otros ajustes para su caso (GPU, número de
  cámaras, transmisión).
- Si un valor es inválido, IaFrame no arranca y el log indica la variable, el valor y el rango permitido.
- Los cambios se aplican en el siguiente arranque: `detener` y luego `iniciar` (ver [§5](#5-instalar-y-gestionar-el-servicio)).

Para crearlo desde PowerShell, sin riesgo de que quede como `.env.txt`:

```powershell
@"
IAFRAME_CORE_URL=https://su-servidor-iaframecore
IAFRAME_ENROLLMENT_TOKEN=pegue-aquí-el-token
IAFRAME_HEALTH_PORT=8765
SRT_ENABLED=true
"@ | Set-Content -Path C:\IaFrame\.env -Encoding utf8
```

---

## 5. Instalar y gestionar el servicio

IaFrame se instala como **tarea programada de Windows** que arranca con el equipo, con la cuenta SYSTEM y sin que haga falta iniciar sesión.
Si el programa se detiene por un error, la tarea lo vuelve a lanzar. También se instala el servicio **IaFrameLicd**, el agente de
licencia que habla con el TPM.

Abra **PowerShell como administrador**: menú Inicio → escriba "PowerShell" → clic derecho → *Ejecutar como administrador*.

### Instalar

```powershell
powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion instalar -Carpeta C:\IaFrame
```

Resultado esperado: `Tarea 'IaFrame' instalada y arrancada. Log: C:\IaFrame\log_file.log`

### Acciones disponibles

Todas siguen el mismo formato. Ejecútelas como administrador:

```powershell
powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion <acción>
```

| Acción | Qué hace |
|---|---|
| `instalar` | Registra la tarea `IaFrame` y el servicio `IaFrameLicd`, y los arranca |
| `estado` | Muestra el estado de la tarea, si el proceso está en marcha y la respuesta de salud |
| `detener` | Parada ordenada: el programa cierra cámaras y transmisiones y guarda su estado. Si en 90 s no ha terminado, se fuerza |
| `iniciar` | Vuelve a arrancar la tarea |
| `desinstalar` | Detiene el programa de forma ordenada y elimina la tarea. No borra archivos |

> Use siempre `detener` para parar IaFrame. Evite cerrar el proceso desde el Administrador de tareas, porque se pierden datos pendientes.

### El agente de licencia (IaFrameLicd)

`instalar` lo registra automáticamente. También puede gestionarlo por separado:

```powershell
Get-Service IaFrameLicd                 # debe estar "Running"
C:\IaFrame\iaframe-licd.exe estado      # TPM detectado, fabricante del chip y datos del equipo
Restart-Service IaFrameLicd             # reiniciar el agente
```

---

## 6. Licencia

La licencia queda ligada al **chip TPM 2.0** del equipo: una licencia copiada a otro equipo no funciona. El proceso es así:

1. **Primer arranque sin licencia.** IaFrame se da de alta en IaFrameCore con el token de enrolamiento y publica su **solicitud de
   licencia**, que contiene los datos de su TPM. Mientras no tenga licencia, el equipo aparece en la web pero no procesa cámaras.
2. **Descargar la solicitud.** En la web de IaFrameCore, vaya a *Enrolamiento y licencias de hosts*, seleccione el equipo y descargue la solicitud
   (archivo `.json`).
3. **Enviarla a soporte**, que genera la licencia para ese equipo.
4. **Subir la licencia** recibida en la misma pantalla de la web. IaFrame la recoge solo, en menos de un minuto, y empieza a funcionar. No
   hace falta reiniciar ni copiar archivos al equipo.

Tenga en cuenta:
- **No borre el TPM** (*Borrar TPM* en Windows o en la BIOS) ni lo desactive. Si lo hace, la licencia deja de valer y hay que
  pedir una nueva.
- **No borre la carpeta `C:\ProgramData\IaFrame\licd`**. Guarda la llave del agente, que el propio TPM protege y que no sirve en otro equipo.
- Hay que pedir una licencia nueva si se borra el TPM, si se borra esa carpeta, si se **reinstala Windows** (la carpeta se pierde)
  o si se **cambia la placa base**. Cambiar la GPU, el disco o la RAM, o reinstalar o actualizar IaFrame, no lo exige.

---

## 7. Comprobar que funciona

1. **Estado del servicio**:

   ```powershell
   powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion estado
   ```

   Lo normal es `Tarea: Running. Proceso: en ejecución` y `Salud (200): ...`.

2. **Log**: `C:\IaFrame\log_file.log`. Rota a los 5 MB y guarda hasta 3 copias anteriores (`log_file.log.1`…). Para verlo en vivo:

   ```powershell
   Get-Content C:\IaFrame\log_file.log -Tail 50 -Wait
   ```

   Sale con Ctrl+C.

3. **Web de IaFrameCore**: el equipo debe aparecer conectado, y las cámaras asignadas, con video.

> **El primer arranque tarda varios minutos más de lo normal.** IaFrame prepara cada modelo de IA para la GPU de ese equipo (TensorRT), y el
> antivirus analiza los archivos nuevos. El resultado se guarda en `dependencias\`, así que los arranques siguientes son rápidos.
> Se repite solo si cambia la GPU o el driver.

---

## 8. Actualizar a una versión nueva

Se conservan la configuración, la licencia, el alta en IaFrameCore y los modelos. Solo se reemplazan los archivos del programa.

1. Descargue, verifique y descomprima la versión nueva ([§2](#2-descarga-y-verificación) y [§3](#3-instalación), paso 1).
2. En PowerShell como administrador:

   ```powershell
   $nueva = "C:\Descargas\IaFrame\IaFrame-4.0.1"     # carpeta descomprimida de la versión nueva

   # Detener IaFrame y el agente de licencia
   powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion detener
   Stop-Service IaFrameLicd

   # Reemplazar los archivos del programa (_internal se borra antes para que no queden archivos de la versión anterior)
   Remove-Item C:\IaFrame\_internal -Recurse -Force
   Copy-Item "$nueva\*" C:\IaFrame -Recurse -Force

   # Arrancar de nuevo
   Start-Service IaFrameLicd
   powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion instalar -Carpeta C:\IaFrame
   ```

   Volver a ejecutar `instalar` actualiza la tarea con el script nuevo y la arranca.

3. Compruebe el resultado como en [§7](#7-comprobar-que-funciona). En la web, el equipo debe mostrar la versión nueva.

**No borre** `.env`, `dependencias\`, `Licencia.lic`, `estado_host.json` ni la base de datos local. Son los archivos que crea el programa
y los que añadió usted.

**Si las notas de la versión piden una carpeta `dependencias` nueva** (la 4.0.1 la pide), haga también esto con el programa detenido, entre los pasos de
"Reemplazar" y "Arrancar":

```powershell
Rename-Item C:\IaFrame\dependencias dependencias.anterior
& "C:\Program Files\7-Zip\7z.exe" x C:\Descargas\IaFrame\IaFrame-dependencias-4.0.1.7z.001 -oC:\IaFrame
```

Si la carpeta anterior tenía datos de eventos (`data_events\`, `thumbnails\`), muévalos a la nueva. Cuando todo funcione, borre
`dependencias.anterior`. La primera vez, IaFrame vuelve a preparar los modelos para la GPU (varios minutos).

---

## 9. Desinstalar

En PowerShell como administrador:

```powershell
powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion desinstalar
C:\IaFrame\iaframe-licd.exe desinstalar
```

Después puede borrar `C:\IaFrame`. Si piensa reinstalar en el mismo equipo, guarde antes una copia de `.env`, `dependencias\`,
`Licencia.lic` y `estado_host.json`, y **no borre** `C:\ProgramData\IaFrame\licd`: sin esa carpeta hace falta una licencia nueva.

---

## 10. Problemas frecuentes

### Descarga y descompresión

| Síntoma | Causa y solución |
|---|---|
| 7-Zip: *No se puede abrir el archivo como archivo* o *Final de datos inesperado* | Falta un volumen o está incompleto. Compruebe las huellas ([§2](#verificar-la-descarga)) y vuelva a descargar el que falle. Todos los volúmenes deben estar en la misma carpeta |
| Windows no abre el `.001` | Windows no trae soporte para volúmenes `.7z`. Instale 7-Zip y use *7-Zip → Extraer aquí* |
| 7-Zip: *Contraseña incorrecta* o *No se puede abrir el archivo cifrado* en `IaFrame-dependencias-…` | La contraseña no es la de esa versión de `dependencias`, o se copió con espacios de más. Escríbala a mano o pídala de nuevo a soporte |
| Aviso de SmartScreen *Windows protegió su PC* al ejecutar algo | Archivos marcados como descargados de Internet. Ejecute `Unblock-File` ([§2](#quitar-la-marca-de-descargado-de-internet)) sobre la descarga y vuelva a descomprimir |

### Instalación del servicio

| Síntoma | Causa y solución |
|---|---|
| `Ejecute como administrador` | PowerShell no se abrió como administrador. Ciérrelo y ábralo con *Ejecutar como administrador* |
| `No existe C:\IaFrame\IaFrame.exe` | Se copió la carpeta `IaFrame-X.Y.Z` dentro de `C:\IaFrame` en lugar de su contenido. `IaFrame.exe` debe quedar directamente en `C:\IaFrame` |
| `Falta integridad.json junto a IaFrame.exe` | La copia está incompleta. Vuelva a copiar el contenido del paquete |
| `...no se puede cargar porque la ejecución de scripts está deshabilitada en este sistema` | Falta `-ExecutionPolicy Bypass` en el comando. Use los comandos tal como aparecen en este manual |
| `No se pudo instalar el agente de licencia` | Ya hay un servicio `IaFrameLicd` de otra carpeta o a medio instalar. Ejecute `C:\IaFrame\iaframe-licd.exe desinstalar` y repita `instalar` |
| `Tarea: no visible (la tarea es de SYSTEM...)` en `estado` | Consulta hecha sin permisos de administrador. Repítala como administrador |
| `Docker`: *error gathering device information... "/dev/tpmrm0"* | Docker Desktop no está soportado en Windows (ver [§1](#1-requisitos)). Use esta instalación nativa |

### Arranque del programa

| Síntoma | Causa y solución |
|---|---|
| El log muestra `[Integridad] El host no arranca: ...` (código de salida 4) | Se modificó, añadió o borró un archivo del programa, falta `integridad.json` o el antivirus puso un archivo en cuarentena. Reinstale el paquete completo ([§8](#8-actualizar-a-una-versión-nueva), paso 2) y añada la exclusión del antivirus |
| El log indica una variable del `.env` con valor inválido | Corrija el valor que indica el mensaje (decimales con punto, sin comentarios al final de la línea) y vuelva a `iniciar` |
| No se puede conectar con IaFrameCore / errores de registro | Revise `IAFRAME_CORE_URL`, la conexión de red, el proxy o el firewall hacia el servidor. El servicio reintenta solo cada 30 s |
| Token de enrolamiento rechazado o caducado | Cree un token nuevo en la web, cámbielo en `.env` y reinicie (`detener` + `iniciar`). Después del alta el token ya no se usa |
| `torch.cuda.is_available()` es `False`, o no se usa la GPU | Driver NVIDIA anterior a 580, GPU no soportada (Pascal o anterior) o driver dañado. Actualice el driver desde nvidia.com y reinicie el equipo |
| El log muestra que no encuentra un modelo (`No such file`, `no existe`) en `dependencias/weights/...` | Falta la carpeta `dependencias` o es de una versión anterior. Extraiga la de la release indicada en las notas de la versión ([§3](#3-instalación), paso 3). Debe quedar en `C:\IaFrame\dependencias\weights\`, sin una carpeta `dependencias` dentro de otra |
| El primer arranque tarda mucho | Normal: preparación de los modelos para la GPU y análisis del antivirus ([§7](#7-comprobar-que-funciona)) |
| `Salud: sin respuesta o 503` justo después de arrancar | El programa aún está arrancando o preparando modelos. Espere unos minutos y repita `estado` |
| El programa se reinicia cada ~30 s | Revise el final de `log_file.log`: el motivo aparece justo antes de cada reinicio |

### Licencia

| Síntoma | Causa y solución |
|---|---|
| `no se pudo contactar con el agente de licencia iaframe-licd` | El servicio `IaFrameLicd` no está en marcha. Ejecute `Get-Service IaFrameLicd` y `Start-Service IaFrameLicd`. IaFrame reintenta solo |
| `iaframe-licd estado` muestra `"tiene_tpm": false` | TPM desactivado en la BIOS/UEFI. Actívelo (Intel PTT, AMD fTPM o Security Device Support) y compruébelo con `Get-Tpm` |
| `iaframe-licd estado` muestra `tiene_ak: false` y `Keyset does not exist` | **Es normal** si lo ejecuta desde su usuario: la llave del agente pertenece a la cuenta del servicio. El campo `nota_ak` lo explica |
| `Licencia no pertenece a este equipo` | La licencia se generó para otro equipo, o se borró el TPM o la carpeta `C:\ProgramData\IaFrame\licd`, se reinstaló Windows o se cambió la placa. Descargue una solicitud nueva desde la web y pida otra licencia |
| `otro motor de IaFrame usa la licencia de este equipo` | Ya hay otro IaFrame en marcha en el mismo equipo (dos instalaciones o dos copias). Solo puede funcionar uno por TPM. Si acaba de reiniciar el programa, se resuelve solo en unos 90 s |
| El agente no arranca y el puerto local `47811` está ocupado | Otro programa usa ese puerto. Consulte cuál con `Get-NetTCPConnection -LocalPort 47811` y contacte con soporte |

---

## 11. Datos para soporte

Si necesita ayuda, envíe:

1. La versión instalada (aparece en la web de IaFrameCore o en el nombre del paquete descargado).
2. La salida de estos comandos, ejecutados en PowerShell como administrador:

   ```powershell
   powershell -ExecutionPolicy Bypass -File C:\IaFrame\servicio_windows.ps1 -Accion estado
   C:\IaFrame\iaframe-licd.exe estado
   Get-Tpm
   nvidia-smi
   ```

3. El archivo `C:\IaFrame\log_file.log` (y `log_file.log.1` si el problema empezó hace tiempo).

**No envíe** el archivo `.env` completo: contiene el token de enrolamiento. Si soporte necesita la configuración, borre antes la
línea `IAFRAME_ENROLLMENT_TOKEN`.
