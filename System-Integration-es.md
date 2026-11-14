[English](System-Integration) · **Español**

# Integración con el sistema

CyberWall se integra profundamente con Windows mediante la bandeja del sistema, un servicio de Windows y el inicio automático.

---

## Bandeja del sistema

### Icono de la bandeja
El icono de la bandeja del sistema muestra:
- El modo actual del cortafuegos (con colores distintivos)
- Un indicador de actividad de red
- Un menú contextual al hacer clic derecho

### Estados del icono
| Estado | Apariencia |
|---|---|
| **Activo** | Escudo cian, filtrado activado |
| **Desactivado** | Escudo gris, filtrado apagado |
| **Aplicado por el servicio** | Escudo cian, la información sobre herramienta nombra el servicio de Windows |

La información sobre herramienta indica si el filtrado está activo, y al cerrar la ventana hacia la bandeja se muestra una vez un aviso que explica que el tráfico sigue filtrándose en segundo plano.

### Menú contextual
Haz clic derecho sobre el icono de la bandeja para ver:
| Acción | Descripción |
|---|---|
| **Interruptor de protección** | Activa o desactiva el filtrado (muestra el modo actual) |
| **Mostrar / Ocultar CyberWall** | Alterna la visibilidad de la ventana principal |
| **Notificaciones** | Abre la pestaña integrada de Notificaciones |
| **Configuración** | Abre la pestaña Configuración |
| **Registro de bloqueos** | Abre la pestaña Registro de conexiones |
| **Estadísticas** | Abre la pestaña Estadísticas |
| **Widget flotante** | Muestra u oculta el widget flotante de tráfico de red |
| **Pausar avisos flotantes** | Silencia temporalmente los avisos emergentes (15 minutos, 1 hora o hasta el reinicio) |
| **Ayuda** | Wiki, FAQ, historial de cambios, web, donaciones, acerca de, buscar actualizaciones |
| **Más de CyberGems** | Explora otras aplicaciones de escritorio de CyberGems |
| **Salir** | Cierra CyberWall |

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
1. CyberWall consulta GitHub Releases al iniciar
2. Cuando hay una actualización, aparece un aviso emergente
3. Se descarga con un indicador de progreso
4. El instalador descargado se verifica contra el SHA256 publicado
5. El instalador solo se ejecuta si la suma coincide; en caso contrario se descarta

### Ajustes de actualización
| Ajuste | Descripción |
|---|---|
| **Comprobación automática** | Buscar actualizaciones al iniciar (activado/desactivado) |

### Actualización manual
1. Menú de la bandeja → Ayuda → **Buscar actualizaciones**, o menú `•••` de la barra de título → **Buscar actualizaciones...** (`Ctrl+Shift+U`)
2. O bien: usa la barra de actualización integrada en la pestaña **Acerca de** (`F1`)
3. O bien: descarga el instalador más reciente desde Releases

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
