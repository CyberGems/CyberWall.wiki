[English](Settings) · **Español**

# Configuración

Las preferencias de CyberWall viven en la pestaña **Configuración** de la ventana principal, agrupadas en seis secciones: **General y apariencia**, **Ubicación y alertas**, **Sistema**, **Reglas del firewall**, **Respaldos** y **Restablecer preferencias**. Los cambios se aplican y se guardan de inmediato.

Los modos del cortafuegos (**Preguntar**, **Bloquear todo**, **Killswitch**) se cambian desde la barra de herramientas de la ventana principal, no desde Configuración.

---

## Buscar ajustes

En la parte superior de las secciones hay un campo de búsqueda, fijado bajo la cabecera mientras se desplaza el contenido de Configuración. Conserva el foco al abrir Configuración.

Escribe una palabra o parte de una palabra para filtrar las seis secciones en el sitio. La búsqueda no distingue mayúsculas ni acentos, y todas las palabras deben aparecer en el mismo ajuste.

- La búsqueda cubre las etiquetas de los ajustes, las descripciones, los subtítulos, los nombres de sección, los nombres de temas y tintes, y las etiquetas de opciones como idiomas, monitores, adaptadores, frecuencias de respaldo y número de copias.
- Nunca busca valores actuales, rutas de archivo, secretos ni el contenido de los respaldos.
- Los resultados conservan el orden original de las secciones, con un contador localizado y un mensaje localizado cuando no hay coincidencias.
- Los controles coincidentes siguen visibles y editables, y las filas condicionales siguen sus propios interruptores. Al limpiar la búsqueda se restauran todas las secciones y el pie de versión.

Pulsa `Ctrl+F` para enfocar y seleccionar el campo desde cualquier parte de Configuración. `Escape` limpia primero una consulta no vacía y mantiene Configuración abierto; con la consulta vacía vuelve a la pestaña anterior. Mientras un campo de grabación de atajos tiene el foco, captura la siguiente combinación y la búsqueda no le quita `Ctrl+F`.

---

## General y apariencia

| Ajuste | Descripción |
|---|---|
| **Idioma de la interfaz** | English, Español, Deutsch, Français, Italiano o Português (Brasil), aplicado a ventanas, notificaciones, menús y métricas sin reiniciar; el primer arranque sigue el idioma de presentación de Windows |
| **Tema de la interfaz** | Tarjetas de tema **CyberWall** (predeterminado), **Gris** o **Claro** con vistas previas en miniatura pintadas con el tinte activo; se aplica al instante sin reiniciar |
| **Color de acento del tema** | Cian (predeterminado), Azul, Violeta, Fucsia, Rosa, Rojo, Coral, Ámbar, Verde o Plata; recolorea resaltados y acentos en los tres temas, y Plata produce gris monocromo; cada muestra indica su nombre en una ayuda emergente |
| **Configuración rápida** | **Mostrar configuración rápida** repite la configuración inicial de tres pasos para idioma, aspecto, modo del cortafuegos, comportamiento de la bandeja y sonido de avisos |

---

## Ubicación y alertas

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
| **Adaptador de red** | Detección automática del adaptador principal o un adaptador fijado para los gráficos de tráfico en vivo |

Las solicitudes interactivas de permiso siempre se muestran y nunca se pausan. Los interruptores de categoría solo controlan los avisos flotantes regulares, que también aparecen en el panel de Notificaciones.

---

## Sistema

La tarjeta se divide en cuatro grupos.

### Arranque y cierre

| Ajuste | Descripción |
|---|---|
| **Ejecutar al iniciar Windows** | Inicia CyberWall al iniciar sesión en Windows; refleja el registro de inicio real de Windows y está desactivado por defecto en instalaciones nuevas |
| **Iniciar minimizado** | Arranca oculto en la bandeja del sistema; activado por defecto. Solo afecta al arranque con Windows, así que abrir CyberWall a mano siempre muestra la ventana |
| **Enviar a la bandeja al cerrar** | El botón de cierre oculta la ventana en lugar de salir; activado por defecto |

### Actualizaciones y contenido

| Ajuste | Descripción |
|---|---|
| **Avisos de actualización** | Busca actualizaciones al iniciar CyberWall y muestra un aviso cuando hay una disponible; activado por defecto |
| **Mostrar recomendaciones de CyberGems** | Muestra el catálogo de aplicaciones CyberGems en el menú de la bandeja y en Acerca de; activado por defecto |

### Avisos y seguridad

| Ajuste | Descripción |
|---|---|
| **Bloquear avisos sin respuesta** | Desactivado por defecto. Activado: el aviso sin respuesta guarda una regla de bloqueo persistente al agotarse el tiempo. Desactivado: se cierra sin bloquear y vuelve a preguntar en la próxima conexión |
| **Tiempo de espera del aviso** | 30 segundos, 1, 2, 5 (predeterminado), 10, 15 o 30 minutos |

### Atajos

| Ajuste | Descripción |
|---|---|
| **Atajo global** | Muestra u oculta la ventana de CyberWall desde cualquier aplicación; **Alt+Mayús+W** por defecto. Haz clic en el campo y pulsa una combinación; **Restaurar atajo** recupera la predeterminada y **Limpiar atajo** la desactiva |
| **Atajo del widget** | Muestra u oculta el widget flotante de tráfico desde cualquier aplicación; **Alt+Mayús+F2** por defecto. Mismos controles de captura, restauración y limpieza |

Un atajo que ya pertenece a otra aplicación se rechaza y el campo lo indica. Los dos campos no pueden tener la misma combinación: se avisa en el segundo en lugar de dejarlo muerto en silencio. Espacio, Tabulador, Insertar y Escape se rechazan porque Windows los reserva.

El interruptor general del cortafuegos está en la ventana principal. Usa **Acerca de** para buscar actualizaciones manualmente y ver el resultado.

---

## Reglas del firewall

| Ajuste | Descripción |
|---|---|
| **Limpiar todas las reglas** | Elimina todas las reglas de programas de la lista del cortafuegos; antes se guarda una copia de seguridad. El botón dice **Limpiar reglas** |

El botón usa el estilo destructivo y pide confirmación. No forma parte de **Restablecer valores por defecto**.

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

---

## Restablecer preferencias

**Restablecer** devuelve las preferencias a los valores con los que viene una instalación nueva, tras un diálogo de confirmación. Se restablecen el tema y el tinte de acento, la posición y el sonido de las notificaciones, ambos atajos, los ajustes de respaldo, los interruptores de arranque y cierre, y el bloqueo automático de avisos.

El cambio es inmediato: el tema, los atajos y la tarea de inicio de sesión se reaplican sin reiniciar.

Estos valores se dejan intactos a propósito, porque identifican al usuario, describen la seguridad del cortafuegos o pertenecen a la sesión en curso:

- El idioma de la interfaz
- El interruptor general y el modo del cortafuegos
- Las reglas de programas y su estado en el cortafuegos
- El estado del asistente de primer arranque
- La posición y el tamaño de la ventana principal y del widget flotante
- El adaptador de red fijado
- Los marcadores del último respaldo y el historial de búsquedas

Cuatro preferencias visibles en Configuración también conservan su valor actual, para que la acción se quede dentro de la lista anterior: **Avisos de actualización**, el orden de las notificaciones, si las listas de reglas permitidas y bloqueadas están desplegadas, y los interruptores de visualización del widget flotante (siempre visible, modo compacto, gráfica y sesión). Cámbialas a mano si quieres volver a sus valores por defecto.

El restablecimiento nunca borra reglas del cortafuegos. Para eliminarlas, usa **Limpiar reglas** en [Reglas del firewall](#reglas-del-firewall), que antes guarda una copia de seguridad.
