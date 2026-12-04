[English](Settings) · **Español**

# Configuración

Las preferencias de CyberWall viven en la pestaña **Configuración** de la ventana principal, agrupadas en cuatro bloques: **General y Apariencia**, **Ubicación y Alertas**, **Sistema** y **Respaldos**. Los cambios se aplican y se guardan de inmediato.

Los modos del cortafuegos (**Preguntar**, **Bloquear todo**, **Killswitch**) se cambian desde la barra de herramientas de la ventana principal, no desde Configuración.

---

## General y Apariencia

| Ajuste | Descripción |
|---|---|
| **Idioma de la interfaz** | English, Español, Deutsch, Français, Italiano o Português (Brasil), aplicado a ventanas, notificaciones, menús y métricas sin reiniciar; el primer arranque sigue el idioma de presentación de Windows |
| **Tema de la aplicación** | Tarjetas de tema **CyberWall** (predeterminado), **Gris** o **Claro**; se aplica al instante sin reiniciar |

---

## Ubicación y Alertas

| Ajuste | Descripción |
|---|---|
| **Posición de notificación** | Ocho posiciones: cuatro esquinas, centro superior e inferior, y los bordes izquierdo y derecho. Abajo a la derecha por defecto |
| **Monitor de notificación** | El monitor activo bajo el cursor (predeterminado) o una pantalla concreta |
| **Vista previa** | Envía un aviso de prueba para comprobar la posición y el aspecto |
| **Reproducir sonido en avisos de red** | Emite un tono suave cuando una aplicación solicita acceso a la red; activado por defecto |
| **Sonido personalizado** | **Examinar…** elige un archivo de audio y **Restablecer** vuelve al sonido predeterminado |
| **Actualizaciones y cambios de aplicaciones** | Aviso cuando una aplicación cambia de versión o se recompila en disco; activado por defecto |
| **Corte y restablecimiento de internet** | Aviso cuando se corta o vuelve la conexión; activado por defecto |
| **Cambios de estado de protección** | Aviso al activar o desactivar la protección; activado por defecto |
| **Bloqueo automático por tiempo** | Aviso cuando se bloquea automáticamente una conexión sin responder; activado por defecto y solo relevante con el bloqueo automático activo |
| **Adaptador de red** | Detección automática del adaptador principal o un adaptador fijado para los gráficos de velocidad y la telemetría |

Las solicitudes interactivas de permiso siempre se muestran y nunca se pausan; los interruptores de categoría solo controlan los avisos flotantes regulares, que también aparecen en el panel de Notificaciones.

---

## Sistema

| Ajuste | Descripción |
|---|---|
| **Ejecutar al iniciar Windows** | Inicia CyberWall al iniciar sesión en Windows; activado por defecto |
| **Iniciar minimizado** | Arranca oculto en la bandeja del sistema; activado por defecto |
| **Enviar a la bandeja al cerrar** | El botón de cierre oculta la ventana en lugar de salir; activado por defecto |
| **Mostrar recomendaciones de CyberGems** | Muestra el catálogo de aplicaciones CyberGems en el menú de la bandeja y en Acerca de; activado por defecto |
| **Atajo global** | Muestra u oculta la ventana de CyberWall desde cualquier aplicación; **Alt+Mayús+W** por defecto. Haz clic en el campo y pulsa una combinación; **Restaurar atajo** recupera la predeterminada y **Limpiar atajo** la desactiva |
| **Atajo del widget** | Muestra u oculta el widget flotante de tráfico desde cualquier aplicación; **Alt+Mayús+F2** por defecto. Mismos controles de captura, restauración y limpieza |
| **Bloquear avisos sin respuesta** | Desactivado por defecto. Activado: el aviso sin respuesta guarda una regla de bloqueo persistente al agotarse el tiempo. Desactivado: se cierra sin bloquear y vuelve a preguntar en la próxima conexión |
| **Tiempo de espera del aviso** | 30 segundos, 1, 2, 5 (predeterminado), 10, 15 o 30 minutos |
| **Limpiar todas las reglas** | Elimina todas las reglas de programas de la lista del cortafuegos; antes se guarda una copia de seguridad |

El interruptor general del cortafuegos está en la ventana principal. Usa **Avisos de actualización** en Configuración para controlar la búsqueda al iniciar. Usa **Acerca de** para buscar actualizaciones manualmente y ver el resultado.

---

## Respaldos

| Ajuste | Descripción |
|---|---|
| **Respaldos automáticos** | Activados por defecto |
| **Frecuencia de respaldo** | Con cambios, diaria (predeterminada) o semanal |
| **Copias a conservar** | De 1 a 7; 3 por defecto |
| **Carpeta de respaldos** | Ubicación predeterminada o una carpeta elegida; **Examinar…**, **Abrir** y **Restablecer** la gestionan |
| **Respaldar ahora** | Crea una copia manual `.cwbackup` |
| **Restaurar…** | Restaura una copia elegida |

Las instantáneas automáticas, la retención y la restauración selectiva están documentadas en [Copias de seguridad](Backup-es).
