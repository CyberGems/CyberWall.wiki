[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberWall, compilarlo desde el código fuente y ejecutarlo como servicio de Windows.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 de 64 bits o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~100 MB |
| **Entorno de ejecución** | Runtime de escritorio .NET 10 incluido |
| **Privilegios** | Administrador (necesario para el filtrado WFP) |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador más reciente desde [Releases](https://github.com/CyberGems/CyberWall/releases/latest)
2. Ejecuta el instalador `.exe` (requiere Administrador)
3. Elige el idioma del instalador en la primera página (inglés, español, alemán, francés, italiano o portugués)
4. Sigue el asistente de instalación
5. Elige los accesos directos y las opciones de inicio automático
6. Inicia CyberWall

### ZIP portable
1. Descarga el ZIP portable desde Releases
2. Descomprímelo en cualquier carpeta
3. Ejecuta `CyberWall.exe` como Administrador

### Qué hace el instalador
- Instala la aplicación
- Pregunta el idioma del instalador en cada ejecución y lo aplica solo al asistente; CyberWall conserva su propio ajuste de idioma y sigue el idioma de presentación de Windows en el primer arranque
- Crea accesos directos en el menú Inicio
- Crea un acceso directo en el escritorio (opcional)
- Añade la tarea programada de inicio automático opcional cuando marcas **Ejecutar CyberWall al iniciar Windows** (desmarcada por defecto; las actualizaciones conservan tu elección anterior)
- Añade reglas de permiso en el Cortafuegos de Windows para el propio CyberWall

### Windows SmartScreen

Windows puede mostrar una advertencia de SmartScreen la primera vez que ejecutes el instalador de CyberWall; es algo esperado hasta que Windows acumule reputación suficiente para el archivo. Lo mismo puede ocurrir al iniciar la versión portable.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

> El instalador requiere permisos de Administrador; los pasos para omitir SmartScreen son los mismos en el aviso elevado.

### Falsos positivos de antivirus

Algunos motores señalan el instalador de vez en cuando, sobre todo Microsoft (`Trojan:Win32/Wacatac.B!ml`) y Kaspersky (`HEUR:Trojan.Win32.Sdum.gen`).

- En ambos casos se trata de veredictos genéricos de aprendizaje automático y heurísticos sobre instaladores comprimidos sin firmar, no de pruebas de código malicioso.
- Ni el ejecutable de la aplicación ni el archivo portable son señalados.
- El archivo coincide con el SHA256 publicado en las notas de la versión.

Si el navegador cancela la descarga:

1. Abre Descargas con `Ctrl+J`.
2. En Edge, abre el menú `…` junto al archivo, elige **Conservar** y después **Mostrar más → Conservar de todos modos**. En Chrome, haz clic en la flecha junto al archivo y elige **Conservar**.
3. Si después Windows Defender pone el archivo en cuarentena, abre **Seguridad de Windows → Protección contra virus y amenazas → Historial de protección**, selecciona la entrada de CyberWall y elige **Permitir en el dispositivo**.

El archivo portable de la misma versión no se ve afectado y puede usarse en su lugar. También puedes informar del falso positivo a Microsoft mediante el [formulario de envío](https://www.microsoft.com/en-us/wdsi/filesubmission) o a Kaspersky a través de [OpenTIP](https://opentip.kaspersky.com/).

---

## Primer arranque

En el primer inicio, CyberWall abre una guía de bienvenida de tres pasos. El primer paso elige el idioma de la interfaz, el tema y el tinte de acento. El segundo elige el modo inicial del cortafuegos y las preferencias de bandeja o sonido de avisos. El paso final resume el modo activo y el atajo global.

Todas las opciones se pueden cambiar más adelante en Configuración. Para volver a abrir la guía, usa **Configuración → General y apariencia → Mostrar guía de bienvenida**.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **SDK de .NET 10** | La más reciente |
| **Windows 10/11** | Para desarrollo con WFP |

### Compilación

```powershell
# Compilar la solución
dotnet build

# Ejecutar las pruebas
dotnet test

# Ejecutar con privilegios de Administrador (filtrado real)
.\dev-admin.ps1

# Sesión de desarrollo estándar (simulada sin elevación)
.\dev.ps1

# Ejecutar con un proceso de servicio independiente
.\dev.ps1 -WithService
```

### Publicación

```powershell
# Publicar una versión autocontenida para x64
dotnet publish src/CyberWall.UI/CyberWall.UI.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
dotnet publish src/CyberWall.Service/CyberWall.Service.csproj -c Release -r win-x64 --self-contained true -o ./publish-win64
```

---

## Servicio de Windows

### Instalar el servicio
Ejecuta PowerShell como Administrador:
```powershell
.\installer\install.ps1
```

### Ventajas del servicio
- Se ejecuta con la cuenta SYSTEM
- Aplica el modo y el estado guardados en la configuración
- No necesita interfaz de usuario
- Sobrevive al cierre de sesión del usuario

### Gestión del servicio
| Acción | Comando |
|---|---|
| **Iniciar** | `net start CyberWall` |
| **Detener** | `net stop CyberWall` |
| **Desinstalar** | `.\installer\install.ps1 -Uninstall` |

---

## Inicio automático

### Activar/desactivar
- **Configuración** → General → **Ejecutar al iniciar Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio → Activa CyberWall

### Iniciar minimizado
- **Configuración** → General → **Iniciar minimizado**
- La app arranca en la bandeja del sistema

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberWall → Haz clic en **Desinstalar**

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio
- La entrada de inicio automático
- La tarea de vigilancia de recuperación
- Todas las reglas del Cortafuegos de Windows propiedad de CyberWall
- La directiva de perfil de denegación por defecto se restaura al valor predeterminado de Windows

### Qué se conserva
- Reglas y ajustes (en `%ProgramData%\CyberWall`)
- Registros de conexiones

> ⚠️ Para borrar todos los datos, elimina manualmente `%ProgramData%\CyberWall` después de desinstalar.
