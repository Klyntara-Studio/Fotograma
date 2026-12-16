[🇺🇸 English](README.md) | 🇪🇸 **Español**

# Fotograma

Toma capturas de pantalla de tu TV LG webOS con el botón del control que elijas.

> ⚠️ **Experimental.** Hecho por un solo desarrollador, sin soporte oficial de LG ni del proyecto webOS. Ejecuta un servicio en segundo plano como root. Si algo sale mal, tu TV podría fallar o quedarse sin arrancar. Úsalo bajo tu propio riesgo.

Este repositorio solo contiene documentación, imágenes y la app empaquetada (`.ipk`, en Releases). **El código fuente no se publica.**

## Probado en un solo dispositivo

| Dato | Valor |
|---|---|
| Modelo de TV | LG 60UP7750PSB |
| webOS / firmware | 6.0 / 03.53.46 |
| Método de root | SlopBro |
| Homebrew Channel | Instalado, con root |

¿Lo probaste en otro modelo o versión? Abre un issue y cuenta cómo te fue, bien o mal.

## Capturas

| Inicio | Ver códigos |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Button codes](docs/screenshots/codes.png) |

| Capturas | Ajustes |
|---|---|
| ![Screenshots](docs/screenshots/gallery.png) | ![Settings](docs/screenshots/settings.png) |

## Qué hace

- Toma una captura al pulsar el botón elegido, con pulsación corta o manteniéndolo.
- Visor de códigos en tiempo real: pulsas un botón del control, ves su código y nombre, y lo eliges.
- Permite escribir el código a mano.
- Activa o desactiva las capturas con el botón.
- Galería para ver y borrar capturas.
- PNG o JPG, 1920×1080 o 3840×2160.
- Conserva las últimas 20, 50 (por defecto) o 100 capturas, o todas.
- Aviso opcional en pantalla tras cada captura.
- Arranca con la TV una vez configurada.
- Interfaz en español e inglés, detectada del sistema y cambiable en Ajustes.

### Limitaciones conocidas

- El botón elegido **conserva su función normal** en la TV.
- Flechas, OK, Atrás y clic del puntero no pueden usarse como disparador.
- Las capturas con el botón se pausan mientras el visor de códigos está abierto.
- Los códigos son los de entrada de Linux y pueden diferir de los de otras herramientas.
- El video con DRM y las entradas HDMI pueden salir en negro. No está verificado.

## Requisitos

- TV LG webOS rooteada (con cualquier exploit).
- Homebrew Channel instalado y con acceso root.
- Node.js en la TV (`/usr/bin/node`; desarrollado para Node 8.12).

## Instalación

**Opción A (recomendada): Homebrew Channel**

1. Abre Homebrew Channel → Settings → Add Repository.
2. Agrega `https://raw.githubusercontent.com/Klyntara-Studio/Fotograma/main/repository.json`
3. Busca **Fotograma** e instálala.

**Opción B: manual**

Descarga el `.ipk` de [Releases](https://github.com/Klyntara-Studio/Fotograma/releases/latest) e instálalo con tu herramienta habitual.

Después abre Fotograma una vez para que configure su servicio.

**Para desinstalar:** primero usa *Ajustes → Quitar servicio* dentro de la app y luego desinstálala. Las capturas guardadas se conservan.

## Controles

| Control | Acción |
|---|---|
| Flechas | Moverse |
| OK | Seleccionar |
| Atrás | Cerrar el visor, volver a Inicio o salir |
| Puntero del Magic Remote | Apuntar y hacer clic |

## Dónde se guardan las capturas

En `/media/internal/Fotograma`, o en `/media/developer/fotograma` si la primera no permite escribir. Otras apps pueden leer esas carpetas, así que borra lo que sea sensible.

## Seguridad

- El servicio corre **como root** y escucha solo en `127.0.0.1:8790` (no es accesible desde tu red).
- Cada petición exige un token aleatorio generado en tu TV y se comprueba la cabecera `Host`.
- Para detectar el botón lee los dispositivos de entrada de la TV (`/dev/input`), lo que incluye cualquier teclado conectado. Solo lee cuando hay un botón configurado y activado, o con el visor de códigos abierto.
- Los códigos recientes se guardan solo en memoria al usar el visor (hasta 100). Nunca se escriben en disco ni salen de la TV.
- El JavaScript empaquetado está ofuscado. Eso solo dificulta la lectura casual; **no es una protección criptográfica**.

## Diagnóstico

Pon tus propios valores y revisa el registro del servicio:

```sh
TV_HOST=192.168.x.x   # tu TV
TV_PORT=22
TV_KEY=~/.ssh/tu_llave_tv

ssh -p "$TV_PORT" -i "$TV_KEY" root@"$TV_HOST" 'cat /tmp/fotograma.log'
ssh -p "$TV_PORT" -i "$TV_KEY" root@"$TV_HOST" '/var/lib/webosbrew/fotograma/start.sh restart'
```

## Cambios, licencia y créditos

- [Registro de cambios](CHANGELOG.es.md)
- **Licencia:** todos los derechos reservados. Consulta a Klyntara Studio antes de redistribuir o modificar.
- **Créditos:** Klyntara Studio, con ayuda de IA en el desarrollo.
