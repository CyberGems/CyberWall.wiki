[English](How-Do-You-Use) · **Español**

# ¿Cómo se usa CyberWall?

¿Es tu primera vez con CyberWall? Empieza aquí con ejemplos sencillos del día a día para sacarle partido en tus primeros cinco minutos.

Elige la situación que más se parezca a la tuya, sigue dos o tres pasos y listo. Cada ejemplo enlaza con la guía completa por si después quieres más detalles.

---

## 1. Decidir qué apps pueden usar internet

Acabas de instalar algo nuevo y enseguida quiere conectarse.

1. Mantén el modo predeterminado **Preguntar antes de conectar** y ejecuta la app como Administrador cuando CyberWall lo pida.
2. Cuando aparezca el aviso, revisa el nombre de la app, su ruta y el destino.
3. Elige **Permitir siempre** para las apps de confianza, **Bloquear** para las demás o **Permitir una vez** si tienes dudas.

Consejo: Permitir una vez dura unos 10 minutos, ideal para probar sin comprometerte.

Más información: [Motor del cortafuegos](Firewall-Engine-es), [Notificaciones](Notifications-es)

---

## 2. Impedir que una app sospechosa se conecte

Un programa que apenas conoces está enviando datos a algún sitio.

1. Búscalo en la ventana principal y pon su regla en **Bloquear**.
2. Consulta el registro de conexiones para ver a dónde intentó llegar.
3. Si rompe algo que necesitas, vuelve a ponerlo en Permitir con un clic.

Consejo: las reglas de bloqueo son persistentes, así que seguirá bloqueada tras reiniciar.

Más información: [Motor del cortafuegos](Firewall-Engine-es), [Supervisión de conexiones](Connection-Monitoring-es)

---

## 3. Silenciar los avisos durante una partida o una presentación

Las ventanas emergentes en mitad de la pantalla completa son lo peor.

1. Antes de empezar, cambia a **Bloquear todo** para silenciar las apps desconocidas sin afectar a las que ya permitiste.
2. ¿Necesitas silencio total? Usa **Killswitch** para bloquearlo todo.
3. Vuelve a **Preguntar antes de conectar** cuando termines.

Consejo: los avisos sin respuesta se cierran a los 5 minutos por defecto sin guardar una regla (la app sigue bloqueada por la denegación por defecto y espera en el Centro de notificaciones hasta que decidas). Activa **Bloquear automáticamente los avisos sin respuesta** en Configuración si prefieres un bloqueo persistente automático al vencer el tiempo.

Más información: [Motor del cortafuegos](Firewall-Engine-es)

---

## 4. Ver quién está usando tu conexión ahora mismo

Internet va lento y quieres saber quién se lo está comiendo.

1. Abre el **Monitor de tráfico** para ver el ancho de banda en vivo por app.
2. Consulta **Estadísticas** para identificar a los mayores consumidores a lo largo del tiempo.
3. Bloquea o permite directamente a partir de lo que descubras.

Consejo: los avisos emergentes muestran las conexiones nuevas con el icono de la app, la dirección, la IP y la bandera del país.

Más información: [Monitor de tráfico y estadísticas](Traffic-Monitor-Statistics-es), [Notificaciones](Notifications-es)

---

## 5. Confiar una sola vez en tus apps de diario

No quieres responder al mismo aviso todos los días.

1. La primera vez que tu navegador, correo o juego lo pida, elige **Permitir siempre**.
2. CyberWall guarda una regla por ruta de la app, así que a partir de ahí funciona sin preguntar.
3. Las herramientas auxiliares, como los actualizadores, se resuelven automáticamente en casos conocidos como Git.

Consejo: revisa tus reglas una vez al mes, busca por nombre y borra lo que ya no uses.

Más información: [Motor del cortafuegos](Firewall-Engine-es)

---

## 6. Ajustar los avisos para que sean cómodos, no ruidosos

Quieres protección sin interrupciones constantes.

1. Elige la posición de los avisos y el monitor que mejor se adapten a tu equipo.
2. Desactiva los tipos de aviso que no necesites, como los de versión o de protección.
3. Mantén el sonido del aviso o configura un tono personalizado que sí llame tu atención.

Consejo: activa las instantáneas automáticas `.cwbackup` o restaura reglas y preferencias cuando quieras desde **Configuración → Respaldos** antes de cambiar de hardware o reinstalar Windows.

Más información: [Notificaciones](Notifications-es), [Configuración](Settings-es)

---

## ¿Y ahora qué?

Cuando uno de estos pasos te resulte natural, explora el resto a tu ritmo:

- [Motor del cortafuegos](Firewall-Engine-es), [Supervisión de conexiones](Connection-Monitoring-es)
- [Monitor de tráfico y estadísticas](Traffic-Monitor-Statistics-es), [Notificaciones](Notifications-es)
- [Integración con el sistema](System-Integration-es), [Configuración](Settings-es), [Preguntas frecuentes](FAQ-es)
