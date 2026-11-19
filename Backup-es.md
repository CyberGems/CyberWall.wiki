[English](Backup) · **Español**

# Copias de seguridad

CyberWall guarda tus reglas y preferencias en instantáneas `.cwbackup`, con verificación SHA-256 y restauración selectiva. Todo está en **Configuración → Respaldos**.

## Copias automáticas

| Ajuste | Descripción |
|---|---|
| **Copias automáticas** | Crea instantáneas `.cwbackup` automáticas de reglas y ajustes (`Al cambiar`, `Diaria` o `Semanal`) |
| **Retención** | Conserva entre `1` y `7` instantáneas automáticas (predeterminado: `3`) |
| **Carpeta de copias** | Personaliza el directorio de almacenamiento de los archivos `.cwbackup` |

## Copia y restauración manual

**Copia / Restaurar manual** crea una instantánea `.cwbackup` inmediata o abre el modal de restauración selectiva, donde eliges si restaurar reglas, preferencias o ambas, desde cualquier instantánea o desde un archivo `.cwbackup` externo.

Borrar todas las reglas también registra antes una copia de seguridad, así que el conjunto anterior de reglas se puede recuperar.

## Archivos sin formato

Las reglas viven en un archivo de texto, así que puedes copiarlo como red de seguridad extra con CyberWall cerrado:

```
%ProgramData%\CyberWall\rules.json
```

Restaura una instantánea `.cwbackup` con **Restaurar** en Configuración, o vuelve a colocar `rules.json` en `%ProgramData%\CyberWall\` para recuperar tus reglas.

## Relacionado

- [Configuración](Settings-es) — la sección Respaldos y el resto de las pestañas
- [Motor del cortafuegos](Firewall-Engine-es) — cómo se aplican y se verifican las reglas
- [Instalación y configuración](Installation-and-Setup-es) — ubicaciones de datos y qué elimina una desinstalación
