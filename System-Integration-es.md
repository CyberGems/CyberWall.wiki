[English](System-Integration) · **Español**

# Integración con el sistema

CyberWall se integra profundamente con Windows mediante la bandeja del sistema, un servicio de Windows y el inicio automático.

---

## Bandeja del sistema

Consulta [Bandeja del sistema](System-Tray-es) para los estados del icono, todas las entradas del menú y las opciones de pausa de avisos.

---

## Servicio de Windows

### Modo servicio
CyberWall puede ejecutarse como servicio de Windows:
- Se ejecuta con la cuenta SYSTEM
- Sin interfaz de usuario
- Aplica el modo y el estado guardados en la configuración
- Sobrevive al cierre de sesión del usuario

### Instalación del servicio
Instala el servicio con PowerShell (como Administrador):
```powershell
.\installer\install.ps1
```

### Ventajas del servicio
| Ventaja | Descripción |
|---|---|
| **Siempre activo** | Filtrado incluso con la interfaz cerrada |
| **Privilegios SYSTEM** | Control total del acceso a la red |
| **Sin avisos de UAC** | Se instala una vez y se ejecuta siempre |
| **Protección desde el arranque** | Activo desde el inicio del sistema |

### Servicio e interfaz
Solo un anfitrión posee el motor del cortafuegos a la vez:
- Mientras la ventana de escritorio está abierta, ella posee el motor y muestra las ventanas de decisión
- El servicio se aparta y retoma el filtrado cuando se cierra la ventana
- Ambos leen el mismo archivo de reglas, así que el servicio aplica las decisiones tomadas en la ventana

La ventana muestra un aviso cuando es el servicio quien aplica la protección, y el interruptor queda desactivado hasta que se detenga el servicio.

---

## Inicio automático

### Arrancar con Windows
CyberWall puede iniciarse automáticamente:
- Las instalaciones nuevas dejan el inicio automático desactivado salvo que marques **Ejecutar CyberWall al iniciar Windows**; las actualizaciones conservan tu elección y Configuración refleja el registro real de Windows
- **Configuración** → General → **Ejecutar al iniciar Windows**
- O bien: Configuración de Windows → Aplicaciones → Inicio

### Iniciar minimizado
Opción para arrancar oculto:
- La app se ejecuta en la bandeja del sistema
- No se abre la ventana principal al iniciar
- Se accede desde el icono de la bandeja

### Minimizar a la bandeja
Comportamiento del botón de cierre:
- **Minimizar a la bandeja** — Cerrar envía la ventana a la bandeja
- **Salir** — Cierra la app por completo

---

## Actualización automática

### Cómo funciona

El aviso flotante muestra un adelanto de las notas de la versión en cada paso.

1. Elige **Ver en GitHub**, **Omitir versión**, **Más tarde** o **Actualizar ahora**. Si omites una versión, se ocultan sus avisos automáticos. Puedes volver a encontrarla con una búsqueda manual.
2. Al elegir **Actualizar ahora**, el aviso muestra el progreso de la descarga. Puedes continuar en segundo plano o cancelar. CyberWall verifica el paquete con la suma SHA-256 publicada.
3. Una vez verificado el paquete, elige **Más tarde** o **Reiniciar para actualizar**. Si CyberWall ofrece un paquete ZIP, elige **Abrir carpeta de descarga** para instalarlo manualmente.

### Ajustes de actualización

| Ajuste | Descripción |
|---|---|
| **Configuración → Avisos de actualización** | Consulta GitHub Releases al iniciar. Las descargas comienzan al elegir **Actualizar ahora**. |

### Actualización manual

- Usa el menú de la bandeja → **Ayuda → Buscar actualizaciones**, el menú `•••` de la barra de título o `Alt+U`.
- Abre **Acerca de** (`F1`) y elige **Comprobar ahora** para ver el resultado. Si hay una versión nueva, se abre su aviso flotante.
- Vuelve al aviso desde el botón **Actualizar** de la barra de título o **Ver actualización** en el centro de notificaciones.

---

## Compatibilidad con varios monitores

### Detección de pantallas
CyberWall se adapta a configuraciones con varios monitores:
- La ventana principal aparece en el monitor activo
- Las notificaciones en el monitor seleccionado
- Las ventanas de decisión en el monitor donde está el cursor

### Ajustes de monitor
| Ajuste | Descripción |
|---|---|
| **Monitor de notificaciones** | Qué monitor muestra los avisos emergentes |
| **Posición de la ventana** | Recuerda la posición en cada monitor |

---

## Almacenamiento de datos

### Ubicación de archivos
| Archivo | Ruta |
|---|---|
| **Reglas** | `%ProgramData%\CyberWall\rules.json` |
| **Configuración** | `%ProgramData%\CyberWall\settings.json` |
| **Registro de conexiones** | `%ProgramData%\CyberWall\blocked.log` |
| **Notificaciones** | `%ProgramData%\CyberWall\notifications.json` |
| **Base de datos GeoIP** | `%ProgramData%\CyberWall\geo\` |

### Portabilidad de los datos
Todos los datos usan formatos estándar:
- JSON para reglas y ajustes
- Texto plano para los registros
- Fáciles de respaldar y trasladar

La tarea de vigilancia de recuperación guarda dos archivos adicionales en la misma carpeta: `recovery.ps1`, el script que ejecuta la tarea programada, y `engine-heartbeat.txt`, la prueba de que hay un motor activo. Ambos se regeneran automáticamente y pueden borrarse sin riesgo.
