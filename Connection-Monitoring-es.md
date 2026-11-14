[English](Connection-Monitoring) · **Español**

# Supervisión de conexiones

CyberWall ofrece supervisión de conexiones en tiempo real con un visor de registros detallado y seguimiento de la velocidad de red.

---

## Registro de conexiones

### Qué se registra
Se anota cada conexión bloqueada o permitida:
- Marca de tiempo
- Ruta de la aplicación (con el nombre resuelto en la interfaz)
- Dirección IP remota y puerto
- Dirección (entrante/saliente)
- Acción aplicada (permitida/bloqueada)
- Identificador de proceso (PID)

### Ver el registro
Abre el visor de registros desde:
- Ventana principal → pestaña Conexiones
- Bandeja del sistema → entrada del registro de bloqueos

### Funciones del registro
| Función | Descripción |
|---|---|
| **Actualizaciones en tiempo real** | Los eventos nuevos aparecen al instante |
| **Filtros** | Búsqueda de texto más pastillas Bloqueadas / Permitidas |
| **Búsqueda** | Busca por app, IP, puerto y país |
| **Copiar** | Copia al portapapeles todas las entradas visibles |
| **Abrir archivo** | Abre directamente el archivo de registro sin procesar |
| **Limpiar** | Borra todas las entradas del registro |

### Filtrado
Filtra el registro por:
| Filtro | Descripción |
|---|---|
| **Búsqueda de texto** | Coincidencias por app, IP, puerto o país |
| **Veredicto** | Todas, Bloqueadas o Permitidas |

---

## Supervisión de velocidad de red

### Visualización en vivo
La barra lateral muestra las velocidades de red en tiempo real:
- **Descarga** — Velocidad del tráfico entrante
- **Subida** — Velocidad del tráfico saliente
- **Total de la sesión** — Datos acumulados en esta sesión

### Modos de visualización
| Modo | Descripción |
|---|---|
| **FluidStream** | Visualización animada en forma de onda |
| **Glow Pulse** | Animación de pulso discreta |
| **Estático (desactivado)** | Solo números |

### Formato de velocidad
- Unidades con escala automática (KB/s, MB/s, GB/s)
- Actualización cada segundo
- Indicador de velocidad máxima

---

## Supervisión de conectividad

### Estado de internet
CyberWall supervisa la conectividad a internet:
- **Conectado** — Hay conexión a internet
- **Perdida** — Se perdió la conexión a internet
- **Restaurada** — La conexión se restableció

### Notificaciones
Avisos emergentes para eventos de conectividad:
- Pérdida de la conexión a internet
- Restauración de la conexión a internet

### Caso de uso
- Detectar cortes de red
- Supervisar conexiones VPN
- Seguir la estabilidad de la conexión

---

## Monitor de información de aplicaciones

### Detección de cambios de versión
CyberWall vigila los ejecutables que ya tienen reglas y avisa cuando cambian:
- Supervisa la información de versión, el tamaño y la fecha de escritura del ejecutable
- Añade una notificación cuando cambia una app permitida
- Opcionalmente muestra un aviso emergente
- Las reglas existentes se mantienen; revísalas manualmente si algo no cuadra

### Funciones del monitor
| Función | Descripción |
|---|---|
| **Seguimiento de versiones** | Registra los cambios de versión de las apps |
| **Detección de cambios binarios** | Detecta cambios de tamaño o de fecha de escritura del ejecutable |
| **Avisos** | Entrada en el centro de notificaciones ante cambios, con aviso emergente opcional |

### Por qué importa
Si una app permitida se sustituye o se actualiza:
- CyberWall registra el cambio como notificación
- Puedes revisar si la regla debe conservarse

---

## Consulta GeoIP

### Base de datos GeoIP local
CyberWall usa una base de datos local de IP a país:
- Datos whois/ASN con licencia CC0, descargados y almacenados en caché local
- Solo datos a nivel de país
- Almacenados en caché local para mejorar el rendimiento

### Qué ves
Para cada conexión:
- Bandera del país
- Nombre del país

### Privacidad
- Las consultas son locales; las IP de destino no se envían a ninguna API geográfica
- Descargar la base de datos requiere acceso a internet
- La base de datos se guarda en `%ProgramData%\CyberWall\geo\`

---

## Almacenamiento del registro

### Archivo de registro
Los registros de conexiones se guardan en:
```
%ProgramData%\CyberWall\blocked.log
```

### Rotación
- Recorte automático cuando el archivo supera los 4 MB
- Conserva las entradas más recientes (últimas 8000 líneas)
- No configurable

### Formato del registro
Formato de texto separado por barras verticales:
- Marcas de tiempo legibles
- Campos separados por `|`
- Compatible con editores de texto
