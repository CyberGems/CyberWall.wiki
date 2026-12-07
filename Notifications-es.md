[English](Notifications) · **Español**

# Notificaciones

CyberWall ofrece avisos emergentes estilo GlassWire y ventanas interactivas de decisión para los eventos de red.

---

## Avisos emergentes

### Apariencia
Los avisos se muestran como notificaciones compactas:
- Icono y nombre de la app
- Dirección de la conexión (↑ Saliente / ↓ Entrante)
- IP remota y puerto
- Bandera del país
- Marca de tiempo

### Tipos de aviso
| Tipo | Descripción |
|---|---|
| **Primera actividad de red** | Nueva conexión detectada para una app |
| **Información de la app** | Cambió la versión de la aplicación |
| **Evento de internet** | Pérdida o restauración de la conectividad |
| **Evento de protección** | Protección activada o desactivada |
| **Bloqueo automático** | Un aviso sin respuesta caducó con el bloqueo automático activado en Configuración |

### Centro de notificaciones
Abre **Notificaciones** desde la barra de título de la ventana principal (`Alt+N`) o desde el menú de la bandeja para revisar los avisos en la pestaña integrada del Centro de notificaciones:
- **Opciones de orden**: ordena los avisos por **Fecha**, **Tipo** o **App**
- **Descartar uno a uno**: pasa el cursor sobre cualquier tarjeta para mostrar el botón de cierre (`X`) y quitarla o marcarla como leída individualmente
- **Decisiones pendientes**: actúa directamente sobre los elementos **Esperando tu decisión** (`PendingDecision`) creados cuando se descarta un aviso o caduca sin bloqueo automático (acciones **Permitir** y **Bloquear** en línea)

### Pausas temporales de avisos
¿Necesitas tranquilidad temporal sin cambiar tus preferencias de notificaciones? Pausa los avisos flotantes desde el menú de la bandeja del sistema (**Pausar avisos flotantes**):
- Por 1 hora
- Por 6 horas
- Por 12 horas
- Por 24 horas (marcado como Sugerido)
- Hasta que los reactive
- Reanudar al instante desde el menú de la bandeja o desde la bandera de estado en Configuración → Notificaciones

### Ajustes de notificaciones
| Ajuste | Descripción |
|---|---|
| **Posición** | Posición en pantalla de los avisos y las ventanas de decisión |
| **Monitor** | Monitor de destino (por defecto sigue al cursor) |
| **Avisos de información de la app** | Notificaciones de cambio de versión |
| **Avisos de internet** | Notificaciones de conectividad |
| **Avisos de protección** | Notificaciones de activación o desactivación de la protección |
| **Avisos de bloqueo automático** | Notificaciones por tiempo de espera (activas cuando el bloqueo automático está activado en Configuración) |

---

## Ventanas de decisión

### Cuándo aparecen
En el modo «Preguntar antes de conectar», aparece una ventana de decisión cuando una app desconocida sin regla intenta conectarse.

### Contenido de la ventana
Cada ventana muestra:
| Elemento | Descripción |
|---|---|
| **Icono de la app** | Icono de la aplicación |
| **Nombre de la app** | Nombre visible |
| **Ruta del ejecutable** | Ruta completa del archivo |
| **Dirección remota** | IP y puerto |
| **Protocolo** | TCP o UDP |
| **Dirección** | Entrante o saliente |
| **País** | Bandera de geolocalización de la IP |

### Acciones disponibles
| Acción | Descripción |
|---|---|
| **Permitir siempre** | Permite la app y guarda una regla persistente |
| **Permitir una vez** | Permite temporalmente (unos 10 minutos) |
| **Bloquear** | Bloquea la app y guarda una regla persistente |
| **Descartar** | Cierra sin guardar una regla (mantiene la app bloqueada por la denegación por defecto, registra una decisión pendiente en el Centro de notificaciones y vuelve a preguntar tras un intervalo de 60 segundos) |

### Temporizador de bloqueo automático
La cuenta atrás de la ventana muestra:
- Con **Bloquear automáticamente los avisos sin respuesta** desactivado (predeterminado): tiempo restante hasta que la ventana se cierre sin guardar una regla, manteniendo la app bloqueada por la denegación por defecto hasta su siguiente intento de conexión
- Con **Bloquear automáticamente los avisos sin respuesta** activado en Configuración: tiempo restante hasta que se guarde automáticamente una regla de bloqueo persistente
- Tiempo de espera configurable (de 30 segundos a 30 minutos; por defecto, 5 minutos)

---

## Notificaciones sonoras

### Sonido de aviso
CyberWall reproduce un tono breve cuando aparece una ventana de decisión:
- Un único sonido de alerta para las ventanas nuevas
- No hay sonidos distintos para eventos de bloqueo o permiso

### Sonidos personalizados
Usa tu propio archivo de audio en lugar del tono integrado:
1. Ve a Configuración → opciones de sonido
2. Indica un archivo de audio personalizado (WAV, MP3)
3. Escucha una vista previa antes de aplicarlo

### Ajustes de sonido
| Ajuste | Descripción |
|---|---|
| **Reproducir sonido al avisar** | Activa o desactiva el sonido de alerta |
| **Ruta de sonido personalizado** | Archivo de audio personalizado |

---

## Posición de las notificaciones

### Posiciones disponibles
Hay ocho posiciones en pantalla (esquinas, centros y lados).
La posición predeterminada es **Abajo a la derecha**.

### Varios monitores
- Selecciona un monitor de destino para las notificaciones
- Por defecto sigue al monitor activo bajo el cursor
- Independiente de la posición de la ventana principal
