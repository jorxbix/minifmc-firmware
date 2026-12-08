# miniFMC firmware (OTA)

Firmwares del reloj miniFMC que se instalan por WiFi desde el menú
UPDATE del propio reloj. El reloj puede instalar cualquier estilo y
conserva los ajustes, la WiFi y los tonos.

| Estilo | Carpeta | Versiones |
|---|---|---|
| PILOT | `pilot/` | `<x.y>` |
| MATRIX | `matrix/` | `M<x.y>` |
| CYBER | `cyber/` | `C<x.y>` |

## manifest.txt

El reloj lee este archivo. Tiene una línea por estilo, con su última versión:

```
ESTILO,VERSION,BYTES,MD5,URL
```

Las líneas vacías y las que empiezan por `#` se ignoran. El reloj
comprueba el tamaño y el MD5 antes de arrancar el firmware nuevo.

## Publicar

No se edita a mano. Lo genera `publicar_ota.sh`, desde el directorio de
trabajo de los proyectos: compila cada estilo, copia su `.bin` y
actualiza `manifest.txt`. Después se hace commit y push de este repo.
