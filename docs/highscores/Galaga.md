# Galaga: soporte oficial de puntuaciones

[Índice de puntuaciones](README.md)

Estado documental: 4 de diciembre de 2026.

## Estado comprobado

Se comprobó el soporte oficial existente en `Arcade-Galaga.sv`, su motor y los MRA. No se añadió otro motor ni se compiló un RBF para este diagnóstico. No consta una nueva prueba física de guardado y restauración en la instalación del usuario.

## Configuración y perfil

El núcleo integra el motor de JimmyStones y expone `Autosave Hiscores`. Los MRA `Galaga (Midway, Set 1)` y `Galaga (Namco)` inspeccionados configuran IOCTL **3** y NVRAM IOCTL **4**, de **51 bytes**.

| Dirección | Longitud hexadecimal |
|---|---|
| `8A20` | `002D` |
| `83ED` | `0006` |

Los parámetros predeterminados `HS_CONFIGINDEX=3` y `HS_DUMPINDEX=4` del motor coinciden con este transporte. No debe trasladarse automáticamente la configuración 5/6 utilizada en otras integraciones.

## Procedimiento de uso y validación

Activar `Autosave Hiscores`, guardar los ajustes y recargar el núcleo. Abrir el OSD solicita guardar cuando hay cambios. La opción se oculta si el motor no ha recibido configuración.

Cada nombre real de MRA determina un archivo en `config/nvram`. Probar una variante no valida la otra: obtener récord, abrir OSD y recargar desde el mismo MRA para comprobar su recuperación. La presencia del perfil o del archivo no constituye por sí sola esa prueba.

## Fuentes y atribuciones

Véanse `Arcade-Galaga.sv`, `rtl/hiscore.v`, los MRA correspondientes y el [repositorio oficial](https://github.com/MiSTer-devel/Arcade-Galaga_MiSTer). Se conservan los autores, licencias y avisos originales; esta documentación no atribuye una integración nueva al autor de las modificaciones locales.
