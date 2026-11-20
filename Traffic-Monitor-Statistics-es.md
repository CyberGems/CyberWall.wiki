[English](Traffic-Monitor-Statistics) · **Español**

# Monitor de tráfico y estadísticas

La ventana principal integra cinco pestañas: Cortafuegos, Monitor de tráfico, Registro de conexiones, Estadísticas y Configuración. Esta página trata de Monitor de tráfico y Estadísticas. Las reglas se describen en [Motor del cortafuegos](Firewall-Engine-es) y el registro de eventos en [Supervisión de conexiones](Connection-Monitoring-es).

---

## Pestañas de la ventana principal

| Pestaña | Contenido |
|---|---|
| **Cortafuegos** | Tabla de reglas con indicadores de ancho de banda en vivo |
| **Monitor de tráfico** | Velocidades en vivo, historial de 60 segundos y mayores consumidores |
| **Registro de conexiones** | Registro de eventos en tiempo real |
| **Estadísticas** | Panel de tráfico y seguridad |

El menú de la bandeja abre directamente el registro de conexiones y las estadísticas.

---

## Widget flotante de tráfico de red

CyberWall incluye un widget ligero de escritorio que flota sobre las demás aplicaciones:
- **Gráficos de rendimiento con curvas suaves**: muestran en tiempo real las velocidades de descarga y subida con un historial de tráfico continuo.
- **Modos compacto y expandido**: alterna entre una píldora mínima de velocidad y una vista ampliada con gráficos y totales de sesión.
- **Siempre encima**: fija el widget sobre las demás ventanas para vigilar la actividad de red en segundo plano mientras trabajas o juegas.
- **Acceso rápido**: usa el menú del widget para ir directamente al Monitor de tráfico completo o a la ventana principal.
- **Activación**: ábrelo con el atajo global **Alt+Mayús+F2**, desde el botón **Alternar widget flotante de red** de la barra de título (`Ctrl+Shift+W`), desde el menú `•••` (Más opciones) de la barra de título en **«Widget de red...»**, o con el interruptor **Widget flotante** del menú de la bandeja del sistema.

### Selección de adaptador de red
Cambia entre **Automático** (sigue todo el tráfico activo que no sea loopback) y un adaptador concreto desde **Monitor de tráfico**, la cabecera del **widget flotante de tráfico** o **Configuración → Adaptador de red**. El adaptador elegido se comparte y se conserva entre vistas, y al cambiarlo se reinician al instante las series del gráfico y la onda de la cabecera para que las velocidades reflejen la interfaz seleccionada sin picos obsoletos.

---

## Monitor de tráfico

### Velocidades en vivo
- Rendimiento actual de descarga y subida
- Gráfico de historial de tráfico de los últimos 60 segundos
- Velocidades máxima y media de los últimos 60 segundos
- Totales de transferencia de la sesión (recibidos / enviados)
- Adaptador de red activo y número de apps que están transmitiendo

### Mayores consumidores de ancho de banda
Lista ordenada de los 12 procesos activos con mayor rendimiento de subida y descarga en tiempo real:
- Botón **Bloquear** por consumidor (Bloqueo rápido guarda una regla de bloqueo)
- Clic derecho sobre un consumidor: buscar en internet, copiar ruta, abrir la carpeta del ejecutable

### Indicadores de velocidad en las filas de reglas
Cada fila de la tabla de reglas del cortafuegos muestra un indicador del ancho de banda en vivo de esa app.

---

## Estadísticas

### Tarjetas de resumen
| Tarjeta | Descripción |
|---|---|
| **Eventos totales** | Eventos procesados en el periodo seleccionado |
| **Bloqueados** | Conexiones bloqueadas (amenazas y reglas) |
| **Permitidos** | Tráfico autorizado |
| **Alcance global** | Países y apps registrados |
| **Volumen de datos** | Totales de transferencia de la sesión |

### Desgloses
- **Aplicaciones principales** — las 5 apps más activas
- **Países de destino principales** — los 10 primeros con banderas y porcentajes
- **Dirección del tráfico** — entrante frente a saliente
- **Puertos y protocolos principales** — los puertos más utilizados

### Periodo y filtros
- Periodos: Todo, Hoy, Últimas 24 horas, Últimos 7 días, Últimos 30 días
- Filtros de veredicto: Todos, Bloqueados, Permitidos

### Acciones
- **Ver registro completo** — abre el registro completo de conexiones
- **Copiar resumen** — copia el resumen de estadísticas al portapapeles
- **Restablecer** — reinicia todas las estadísticas y vacía el registro de eventos (no se puede deshacer)
