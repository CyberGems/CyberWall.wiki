[English](Firewall-Engine) · **Español**

# Motor del cortafuegos

CyberWall aplica una arquitectura de denegación por defecto con el motor de filtrado que ya forma parte de Windows. No instala ningún controlador propio.

---

## Cómo funciona

### Arquitectura
CyberWall opera en dos niveles:

| Capa | Tecnología | Descripción |
|---|---|---|
| **Kernel** | WFP (Windows Filtering Platform) | Informa de las conexiones que bloquea el Cortafuegos de Windows |
| **Usuario** | API COM del Cortafuegos de Windows | Aplica las reglas persistentes por aplicación |

Nunca se instala un filtro WFP personalizado: las decisiones se aplican como reglas en el Cortafuegos de Windows con directivas avanzadas, con `netsh` y PowerShell como alternativas.

### Métodos de detección
| Método | Descripción |
|---|---|
| **Id. de evento 5157** | Detección de bloqueos WFP en tiempo real mediante el registro de auditoría de seguridad |
| **Sondeo TCP** | Sondeo de conexiones cada 400 ms para una cobertura completa |

La subcategoría de auditoría que permite recibir los eventos de bloqueo solo se activa mientras la protección está encendida y se restaura cuando CyberWall se detiene, así que el registro de seguridad no sigue creciendo después.

### Filosofía de denegación por defecto
Las conexiones desconocidas se bloquean por defecto:
1. Una app intenta establecer una conexión de red
2. El Cortafuegos de Windows bloquea la conexión
3. CyberWall detecta el bloqueo y comprueba si existen reglas
4. Si no hay regla → muestra un aviso o bloquea
5. **Permitir siempre** y **Bloquear** guardan reglas persistentes; **Permitir una vez** concede acceso temporal (unos 10 minutos), mientras que descartar un aviso o dejarlo caducar mantiene el tráfico desconocido bloqueado por la denegación por defecto sin guardar una regla persistente

---

## Modos del cortafuegos

### Preguntar antes de conectar (predeterminado)
Cuando una app desconocida intenta conectarse:
- Aparece una ventana emergente de decisión
- Elige **Bloquear**, **Permitir una vez** o **Permitir siempre**
- **Permitir una vez** es temporal (unos 10 minutos); **Permitir siempre** y **Bloquear** guardan una regla persistente; descartar el aviso o dejarlo caducar mantiene la app bloqueada por la denegación por defecto, registra una decisión pendiente y vuelve a preguntar tras un intervalo de 60 segundos
- Bloqueo automático opcional por tiempo de espera para avisos sin respuesta (desactivado por defecto; configurable en Configuración)

### Bloquear todo
Bloquea silenciosamente todas las conexiones desconocidas:
- No se muestran avisos
- Las apps conocidas con reglas de permiso siguen funcionando

### Killswitch
Bloqueo total de la red:
- Bloquea todo el tráfico de red, incluidas las apps permitidas
- No se muestran avisos
- Pensado para emergencias

### Desactivado
Sin filtrado:
- Se permiten todas las conexiones
- La supervisión se detiene mientras está desactivado
- Útil para diagnosticar problemas

### Cambio de modo
Puedes cambiar de modo desde:
- Icono de la bandeja del sistema → menú contextual
- Selector de modo de la barra de herramientas de la ventana principal

El modo elegido se guarda por nombre, así que sigue ahí tras reiniciar aunque lo hayas seleccionado con la protección apagada.

---

## Directiva del cortafuegos y recuperación

### La directiva de perfil
Mientras la protección está activa, la directiva de perfil de todos los perfiles de Windows se ajusta a **bloquear entrante y bloquear saliente**, y cada programa se permite individualmente. Al desactivar la protección se restaura la directiva original, que siempre permite el tráfico saliente, y se eliminan las reglas por aplicación, de modo que un programa bloqueado no queda bloqueado después de apagar el interruptor general.

Las reglas básicas del servicio son la excepción: `CyberWall-Allow-Core-*` mantiene activos DNS (53), DHCP (67 y 68), NTP (123) y loopback (`127.0.0.0/8` y `::1`), y esas reglas permanecen al desactivar la protección. Windows necesita una regla de permiso explícita para el tráfico loopback, así que eliminarlas rompía las aplicaciones que se comunican con `127.0.0.1` mientras se desmontaba el filtrado.

### Orden de restauración verificado
La restauración se aplica en un orden fijo y después se verifica:

| Paso | Qué ocurre |
|---|---|
| 1 | `netsh advfirewall set allprofiles firewallpolicy blockinbound,allowoutbound` se ejecuta primero, porque devuelve el acceso saliente a todos los perfiles a la vez |
| 2 | Sobre ese reinicio se aplica la acción entrante capturada al activar la protección |
| 3 | La directiva efectiva se vuelve a leer mediante la API del cortafuegos, nunca analizando la salida localizada de `netsh` |
| 4 | Si algún perfil sigue bloqueando el tráfico saliente, se repiten una vez el reinicio y las acciones capturadas |

El tráfico saliente siempre se restaura a **permitir**. Si no se puede confirmar la restauración, se conservan las reglas de aplicación para que el equipo no pierda conectividad, y el fallo se informa en el siguiente inicio en lugar de pasar desapercibido.

### Tarea de vigilancia
La directiva de denegación por defecto es un ajuste persistente de Windows, así que un bloqueo inesperado podría dejar el equipo sin conectividad. Mientras la protección está activa, una tarea programada llamada **CyberWall Recovery** comprueba un archivo de latido cada dos minutos:

| Situación | Resultado |
|---|---|
| CyberWall está en ejecución | La tarea no hace nada |
| CyberWall se detuvo de forma inesperada | Se restaura la directiva y se eliminan las reglas residuales |
| No se pudo restaurar la directiva | La tarea sigue activa y lo vuelve a intentar, y se avisa al usuario en el siguiente inicio |

La tarea se desactiva cuando CyberWall se cierra correctamente.

### Desactivar la protección
Usa **Salir** en el menú de la bandeja para cerrar CyberWall por completo. Cerrar la ventana con el botón X solo la minimiza a la bandeja y el filtrado sigue activo en segundo plano. El icono de la bandeja indica el estado: un escudo gris significa que la protección está desactivada.

---

## Reglas

### Tipos de regla
Cada regla combina un veredicto con una dirección:
| Tipo | Descripción |
|---|---|
| **Permitir** | Autoriza el acceso a la red para la app |
| **Bloquear** | Deniega el acceso a la red para la app |
| **Entrante / Saliente / Ambas** | Pueden aplicarse veredictos distintos a las conexiones entrantes y salientes |

### Creación de reglas
Las reglas se crean cuando:
- Respondes a una ventana de decisión con **Permitir siempre** o **Bloquear**
- Editas los veredictos por dirección en el cuadro de edición de la regla

### Reglas inteligentes de cadena de herramientas
CyberWall resuelve automáticamente los ejecutables auxiliares:
- **Git** → Detecta git-remote-https, git-remote-http, ssh, etc.
- **Edge WebView2** → Asigna correctamente los procesos anfitriones

### Almacenamiento de reglas
Las reglas se guardan en:
```
%ProgramData%\CyberWall\rules.json
```

El archivo se escribe de forma atómica, así que una escritura interrumpida nunca puede truncar las reglas guardadas.

### Nombres de regla en el Cortafuegos de Windows
Todas las reglas que crea CyberWall incluyen un hash estable de la ruta del ejecutable, por ejemplo `CyberWall-Allow-chrome~a1b2c3d4`. Sin ese hash, dos programas con el mismo nombre de archivo (dos navegadores, dos instaladores) reemplazarían la regla del otro. Las reglas creadas por versiones anteriores se reconocen y se limpian en el primer inicio.

### Propiedades de las reglas
Cada regla guarda:
| Propiedad | Descripción |
|---|---|
| **Ruta de la app** | Ruta completa al ejecutable (clave de coincidencia) |
| **Nombre de la app** | Nombre visible obtenido de la información del producto |
| **Veredicto** | Permitir o Bloquear |
| **Dirección** | Entrante, Saliente o Ambas, con veredictos independientes por dirección |
| **Identidad de paquete** | Nombre de familia del paquete para apps de la Store o empaquetadas |

---

## Identidad de proceso

### Cómo identifica CyberWall a las apps
Las reglas coinciden por ruta del ejecutable y por identidad de paquete de la Store. La interfaz también muestra información descriptiva:
| Método | Descripción |
|---|---|
| **Ruta de archivo** | Ruta completa del ejecutable (clave de coincidencia de la regla) |
| **Identidad de paquete** | Resolución de paquetes UWP/MSIX |
| **Información de producto** | Versión, empresa y nombre de producto mostrados en la interfaz |
| **Firma digital** | Información del firmante o editor mostrada en la interfaz |

### Resolución de anfitriones WebView2
Asocia los procesos del runtime Edge WebView2 con sus aplicaciones anfitrionas.

---

## Tiempo de espera para bloqueo automático

### Configuración
Cuando no se responde a un aviso dentro del tiempo límite (de 30 segundos a 30 minutos; por defecto, 5 minutos):
- **Comportamiento predeterminado (bloqueo automático desactivado)**: el aviso se cierra sin guardar una regla. La aplicación sigue bloqueada por la directiva de denegación por defecto (con una retención temporal de la conexión pendiente), aparece como **Esperando tu decisión** en el Centro de notificaciones y vuelve a preguntar tras un intervalo de 60 segundos en su siguiente intento de conexión.
- **Bloqueo automático opcional (activado en Configuración)**: CyberWall crea automáticamente una regla de bloqueo persistente al vencer el temporizador y puede mostrar un aviso de bloqueo automático.

### Caso de uso
Evita ventanas emergentes indefinidas en pantalla:
- Mantiene bloqueadas las conexiones desconocidas en segundo plano mientras te ausentas del equipo (con el bloqueo automático activado o desactivado)
- Te permite activar el bloqueo automático persistente en Configuración si quieres que los avisos sin respuesta se guarden de inmediato como reglas de bloqueo permanentes

---

## Gestión de reglas

### Ventana principal
La ventana principal muestra todas las reglas:
- Búsqueda y filtros
- Edición de propiedades de reglas
- Eliminación de reglas

### Menú contextual
Haz clic derecho sobre una regla para ver las acciones:
| Acción | Descripción |
|---|---|
| **Editar** | Modificar las propiedades de la regla |
| **Buscar en internet** | Consultar el proceso en la web |
| **Copiar ruta** | Copiar la ruta del ejecutable |
| **Abrir carpeta** | Mostrar el ejecutable en el Explorador |
| **Quitar** | Eliminar la regla |
