# miniFMC firmware (OTA)

Firmwares del reloj miniFMC que se instalan por WiFi desde el menú
UPDATE del propio reloj. El reloj puede instalar cualquier estilo y
conserva los ajustes, la WiFi y los tonos.

| Estilo | Carpeta | Versiones |
|---|---|---|
| PILOT | `pilot/` | `<x.y>` (desde la 3.0: ciudad y tiempo) |
| PILOTPRO | `pilotpro/` | `<x.y>` (desde la 2.16: METAR, TAF y STATION) |
| MATRIX | `matrix/` | `M<x.y>` |
| CYBER | `cyber/` | `C<x.y>` |

Los cuatro tienen INDEX > STYLE para elegir reloj digital o analógico en
HOME. Hasta el 14-12-2026, `pilot/` (2.14 y 2.15) era lo que ahora es
PILOTPRO, y `analog/` (A1.0 a A1.2) el estilo ANALOG, que ahora es PILOT;
esos binarios se conservan, pero ya no salen en el manifiesto.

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
