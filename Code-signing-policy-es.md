[English](Code-signing-policy) · **Español**

# Política de firma de código

CyberWall aún no está firmado. Ninguna app de CyberGems cumple hoy los requisitos de la firma gratuita para código abierto y todavía no se ha obtenido ningún certificado de firma de código. Si el proyecto recibe donaciones, se destinarían a adquirir uno.

## Qué se firma

Ningún archivo está firmado hoy. La tabla siguiente lista los archivos que se firmarían si se introduce la firma en el futuro:

| Archivo | Descripción |
|---|---|
| `CyberWall.exe` | Aplicación |
| `CyberWall.Service.exe` | Servicio en segundo plano |
| `CyberWall-Setup-vX.Y.Z.exe` | Instalador de Inno Setup |

El archivo portable contendría los mismos binarios firmados de la aplicación y del servicio.

## Funciones del equipo

- **Autores y revisores:** [CyberGems](https://github.com/CyberGems), propietario y único mantenedor del repositorio.
- **Aprobadores:** [CyberGems](https://github.com/CyberGems).

Las versiones se compilan con GitHub Actions a partir de una etiqueta en [CyberGems/CyberWall](https://github.com/CyberGems/CyberWall). El aprobador crea la etiqueta. Hoy no existe ninguna solicitud de firma porque la firma no está activa. Si se introduce, ningún binario se firmaría desde el equipo de un desarrollador ni a partir de código sin etiquetar.

## Orden de firma

El instalador incorpora los archivos publicados, así que el orden importa:

1. GitHub Actions compila y prueba el commit etiquetado.
2. Se firman `CyberWall.exe` y `CyberWall.Service.exe`.
3. El instalador se compila a partir de los binarios firmados y después se firma.
4. El archivo portable se empaqueta a partir de los binarios firmados.
5. La versión publica los archivos firmados junto con su SHA256.

## Metadatos de los artefactos

Si se introduce la firma, los binarios firmados declararían el nombre de producto `CyberWall` y la versión de producto de `Directory.Build.props`. SignPath exigiría estos atributos mediante restricciones de metadatos, y la canalización de publicación fallaría si no coinciden.

## Política de privacidad

La política de privacidad del proyecto es la página de [Privacidad](https://cybergems.org/privacy) de CyberGems. Además, este programa no transferirá información a otros sistemas en red salvo que lo solicite específicamente el usuario o la persona que lo instale o lo utilice.

CyberWall no tiene cuentas, analítica ni informes de fallos, y no envía datos de uso fuera de tu PC. Sus gráficas de velocidad y sus indicadores de actividad son métricas locales leídas de tu PC. Solo se conecta a la red para estas funciones:

- **Comprobación de actualizaciones:** `api.github.com` (la API pública de GitHub Releases), activada por defecto y desactivable en *Configuración*.
- **Banderas de país:** una tabla pública de IP a país descargada del CDN de jsDelivr o unpkg. Solo se consultan, localmente contra esa tabla, las direcciones IP públicas que ya aparecen en las listas de conexiones.
- **Estado de la conexión:** sondas de alcance a `msftconnecttest.com`, `google.com` y `1.1.1.1`, utilizadas por el indicador de conexión.
- **Star:** una petición autenticada a `github.com` mediante tu sesión de GitHub CLI cuando pulsas Star en Acerca de, Más o la bandeja. Si la CLI no está disponible, se abre la página del repositorio.
- **Descarga de actualizaciones:** una descarga desde `github.com` del release que aceptas cuando eliges Actualizar ahora.

Más allá de los metadatos habituales de una petición HTTP (IP de origen y el agente de usuario `CyberWall`), no se transmite ninguna información sobre ti o tu sistema, y el proyecto no recopila ni almacena ninguno de esos datos. Los paquetes de actualización se descargan de GitHub Releases solo cuando el usuario acepta la actualización.

### Política de privacidad

La declaración completa de la app, con la lista de conexiones automáticas y cómo desactivarlas, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberWall/blob/master/PRIVACY.es.md). La declaración general de la suite está en [cybergems.org/es/privacy](https://cybergems.org/es/privacy).

## Verificación

```powershell
Get-AuthenticodeSignature .\CyberWall-Setup-vX.Y.Z.exe | Format-List Status, SignerCertificate
```

Una compilación firmada indicaría `Status: Valid`, un certificado de firmante emitido a nombre de SignPath Foundation y una contra firma con marca de tiempo. Cada versión publica el SHA256 de cada archivo para que las descargas puedan verificarse de forma independiente hoy.

## Estado actual

CyberWall no cumple todavía los requisitos de la firma gratuita para código abierto. Todas las versiones publicadas hasta ahora están sin firmar y se basan en el SHA256 publicado en las notas de la versión; las advertencias de antivirus y de SmartScreen que esto provoca se documentan en [Instalación y configuración](Installation-and-Setup-es).

