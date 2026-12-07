[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberWall.

---

## General

### ¿Qué es CyberWall?
CyberWall es un cortafuegos por aplicación para Windows basado en Windows Filtering Platform (WFP) y en el Cortafuegos de Windows. Utiliza una arquitectura de denegación por defecto que intercepta las conexiones de red desconocidas y te pregunta si quieres bloquearlas, permitirlas una vez o permitirlas siempre.

### ¿CyberWall es gratuito?
Sí. CyberWall es completamente gratuito y de código abierto bajo la licencia `GPL-3.0-only`. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberWall#%EF%B8%8F-donate).

### ¿Por qué necesita CyberWall privilegios de Administrador?
Tanto aplicar las reglas del cortafuegos como leer los eventos de bloqueo del kernel requieren privilegios elevados.

### ¿Sustituye CyberWall al Cortafuegos de Windows Defender?
No. CyberWall funciona junto al Cortafuegos de Windows Defender. Usa el mismo motor de filtrado, pero añade avisos por aplicación y una interfaz más cómoda.

---

## Modos del cortafuegos

### ¿Cuáles son los modos del cortafuegos?
| Modo | Descripción |
|---|---|
| **Preguntar antes de conectar** | Pregunta para cada app desconocida |
| **Bloquear todo** | Bloquea las apps desconocidas sin avisar |
| **Killswitch** | Bloquea todo el tráfico de red |
| **Desactivado** | Sin filtrado |

### ¿Qué modo debería usar?
**Preguntar antes de conectar** es el recomendado para la mayoría de las apps. Ofrece seguridad y te deja decidir qué aplicaciones acceden a la red.

### ¿Qué es Killswitch?
Killswitch es el bloqueo total de la red. Se bloquea todo el tráfico, incluidas las apps permitidas. Resulta útil en situaciones de emergencia.

### ¿Por qué algunas apps pierden internet al cerrar CyberWall?
Cerrar la ventana con el botón X no detiene CyberWall: la minimiza a la bandeja y el filtrado sigue activo, así que los programas que no has permitido continúan bloqueados. Usa **Salir** en el menú de la bandeja para cerrarlo por completo; entonces se restaura la directiva original de Windows para todos los programas.

### ¿Qué pasa si CyberWall se bloquea?
Una tarea programada llamada **CyberWall Recovery** comprueba cada dos minutos si el motor sigue activo. Si no es así, restaura la directiva original del cortafuegos y elimina las reglas residuales, para que el equipo no se quede sin conectividad. La tarea se desactiva de nuevo cuando CyberWall se cierra correctamente.

---

## Reglas

### ¿Cómo creo reglas?
Las reglas se crean automáticamente cuando respondes a un aviso con **Permitir siempre** o **Bloquear**. No hay un cuadro de creación manual de reglas.

### ¿Qué son las reglas inteligentes de cadena de herramientas?
CyberWall resuelve automáticamente los ejecutables auxiliares. Por ejemplo, si permites Git, también permitirá git-remote-https, git-remote-http, ssh y otros programas auxiliares de Git.

### ¿Puedo editar las reglas?
Sí. En la lista de reglas de la ventana principal, haz clic derecho sobre cualquier regla (o abre el cuadro de edición) para cambiar sus veredictos entrante y saliente.

### ¿Cómo respaldo mis reglas?
Usa el sistema de copias integrado en **Configuración → Respaldos** para crear instantáneas `.cwbackup` automáticas o manuales (con reglas, preferencias o ambas), con verificación SHA-256 y restauración selectiva. También puedes copiar el archivo de reglas sin procesar con CyberWall cerrado:
```
%ProgramData%\CyberWall\rules.json
```
Restaura una instantánea `.cwbackup` mediante **Restaurar** en Configuración, o vuelve a colocar `rules.json` en `%ProgramData%\CyberWall\` para recuperar tus reglas.

--- Consulta [Copias de seguridad](Backup-es) para los ajustes implicados.

## Ventanas de decisión

### ¿Por qué sigo viendo avisos de la misma app?
Revisa estas causas:
- **Permitir una vez**: las decisiones temporales caducan a los unos 10 minutos; usa **Permitir siempre** para guardar una regla persistente
- **Aviso descartado o caducado**: cerrar un aviso sin elegir (o dejarlo caducar con el bloqueo automático desactivado) no guarda ninguna regla persistente. La app sigue bloqueada por la directiva de denegación por defecto y vuelve a preguntar tras un intervalo de 60 segundos en su siguiente intento de conexión
- **Regla eliminada**: si borraste la regla, la siguiente conexión vuelve a preguntar

### ¿Qué pasa si no respondo a un aviso?
Por defecto, cuando vence el tiempo de espera (5 minutos), el aviso se cierra sin guardar una regla.

- La aplicación sigue bloqueada por la directiva de denegación por defecto y aparece como **Esperando tu decisión** en el Centro de notificaciones.
- Vuelve a preguntar tras un intervalo de 60 segundos en el siguiente intento de conexión.
- Puedes activar **Bloquear automáticamente los avisos sin respuesta** (y ajustar el tiempo de espera) en Configuración si quieres que CyberWall cree una regla de bloqueo persistente automáticamente al vencer el plazo.

### ¿Puedo desactivar los avisos para apps concretas?
Sí. Responde al aviso con **Permitir siempre**. No volverás a ver avisos de esa app.

---

## Supervisión de conexiones

### ¿Qué se registra?
Cada conexión bloqueada o permitida se anota con: marca de tiempo, ruta de la app, IP/puerto remoto, dirección, acción e identificador de proceso.

### ¿Cómo veo el registro de conexiones?
Abre la pestaña Conexiones de la ventana principal o usa la entrada del registro de bloqueos en el menú de la bandeja.

### ¿Puedo exportar los registros?
No hay exportación a CSV. El visor permite copiar entradas al portapapeles, abrir el archivo de registro sin procesar o vaciarlo. El archivo está en `%ProgramData%\CyberWall\blocked.log`.

---

## Resolución de problemas

### Windows muestra una advertencia de SmartScreen al instalar
Es lo esperado en las versiones nuevas hasta que Windows acumule reputación suficiente para el archivo; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### CyberWall no arranca
- Comprueba que lo ejecutas como Administrador
- Verifica que el runtime de .NET 10 está instalado
- Comprueba que el servicio Registro de eventos de Windows está en ejecución

### No aparecen avisos
- Comprueba que el cortafuegos está activado en Configuración
- Verifica que el modo es «Preguntar antes de conectar»
- Asegúrate de que la app no tiene ya una regla

### Las apps legítimas no pueden conectarse
Comprueba si la app tiene una regla **Permitir siempre**: los programas que aprobaste siguen funcionando y el resto queda bloqueado por diseño. Las apps que se reconectan constantemente (mensajería, editores) son las primeras en notarlo, porque necesitan una conexión nueva para cada petición.
- Comprueba si la app está en la lista de permitidas
- Verifica si está activo el modo «Bloquear todo» o «Killswitch»
- Busca la app en la lista de reglas y confirma que está permitida
- Cambia temporalmente al modo «Desactivado» para hacer la prueba

### Uso elevado de CPU
- Borra los registros de conexiones antiguos
- Reinicia CyberWall

### Conflictos con otros cortafuegos
CyberWall está diseñado para convivir con el Cortafuegos de Windows Defender. Los cortafuegos de terceros pueden causar conflictos; haz pruebas con uno solo activado.

---

## Rendimiento

### ¿CyberWall ralentiza mi internet?
No. El filtrado ocurre en el kernel con una sobrecarga mínima. El impacto en la velocidad de red es insignificante.

### ¿Cuánta memoria consume CyberWall?
CyberWall está diseñado para ser ligero. El consumo real depende del número de reglas, notificaciones y entradas de registro.

### ¿Afecta a los juegos?
CyberWall tiene un impacto mínimo en el rendimiento. Puedes añadir tus juegos a la lista blanca para evitar avisos durante la partida.

---

## Contribuir

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberWall/issues) con:
- Versión de CyberWall
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al observado

### ¿Cómo contribuyo con código?
1. Haz un fork del repositorio
2. Crea una rama para tu funcionalidad
3. Envía una pull request
4. Describe tus cambios en la descripción de la PR

### ¿Cómo ayudo con las traducciones?
Las cadenas de la interfaz están en `src/CyberWall.Common/I18n/`. Envía una PR con tu traducción.

### ¿Cómo puedo donar?
Consulta la [sección de donaciones](https://github.com/CyberGems/CyberWall#%EF%B8%8F-donate) del README principal.
