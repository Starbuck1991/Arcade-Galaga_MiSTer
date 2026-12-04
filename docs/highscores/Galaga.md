# Galaga: soporte oficial de puntuaciones

[Índice de puntuaciones](README.md)

## Estado comprobado

`Arcade-Galaga.sv`, el motor y los MRA oficiales ya incluyen soporte de puntuaciones. Esta documentación describe ese soporte existente; no introduce un motor adicional. La revisión de código y perfiles no acredita por sí sola el funcionamiento en hardware.

## Configuración y perfil

El núcleo integra el motor de JimmyStones y expone `Autosave Hiscores`. Los MRA `Galaga (Midway, Set 1)` y `Galaga (Namco)` inspeccionados configuran IOCTL **3** y NVRAM IOCTL **4**, de **51 bytes**.

| Dirección | Longitud hexadecimal |
|---|---|
| `8A20` | `002D` |
| `83ED` | `0006` |

Los parámetros predeterminados `HS_CONFIGINDEX=3` y `HS_DUMPINDEX=4` del motor coinciden con este transporte. No debe trasladarse automáticamente la configuración 5/6 utilizada en otras integraciones.

## Control de guardado

La opción `Autosave Hiscores` se expone cuando el motor ha recibido configuración. La apertura del OSD solicita una comprobación; la subida depende de la detección de cambios.

## Fuentes y atribuciones

Véanse `Arcade-Galaga.sv`, `rtl/hiscore.v`, los MRA correspondientes y el [repositorio oficial](https://github.com/MiSTer-devel/Arcade-Galaga_MiSTer). Se conservan los autores, licencias y avisos originales; esta documentación describe la integración existente.
