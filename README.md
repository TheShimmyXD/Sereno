<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/cabecera-dark.png">
    <img src="docs/cabecera-light.png" alt="Sereno: dice qué gasta batería de fondo y qué apps vuelven, sin root y sin que nada salga del celular">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/TheShimmyXD/Sereno/releases/latest"><img src="https://img.shields.io/github/v/release/TheShimmyXD/Sereno?label=versi%C3%B3n&color=1F5266" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Android-16-1F5266" alt="Android 16">
  <img src="https://img.shields.io/badge/HyperOS-3-1F5266" alt="HyperOS 3">
</p>

El sereno era el vigilante nocturno que rondaba mientras todos dormían. Este hace lo mismo en el
celular: dice qué apps gastan batería de fondo, avisa si vuelve una que ya habías quitado y muestra
cuánta capacidad le queda a la batería. Las cifras salen del propio Android; no promete acelerar nada
ni limpia la memoria.

*Los datos de la imagen son inventados.*

## Qué hace y qué no, todavía

| | Hoy | Todavía no |
|---|---|---|
| **Batería** | Gasto de fondo de cada app, capacidad que queda y ciclos de carga | La gráfica del desgaste en el tiempo |
| **Gasto raro** | Guarda el gasto diario de cada app | Avisar: necesita siete días de datos para comparar cada app consigo misma |
| **Apps que vuelven** | Avisa si reaparece una de su lista de 15 | Quitarla desde la app, sin computador |
| **Quién manda** | Qué apps pueden instalar otras sin preguntar, saltarse el ahorro de batería o dibujar encima | Cambiarlo desde la app |
| **Sistema** | Una foto diaria, para decir qué cambió al actualizarse HyperOS | Probarlo con una actualización real |
| **Audio y video** | Qué formatos no abren en VLC | Corregirlo desde la app |
| **Rastreadores** | | Reconocer los que trae cada app y cortarles el segundo plano |

## Cifras medidas

En un Redmi Note 13 Pro con HyperOS 3.0.308, el 2026-12-25.

| Medida | Valor |
|---|---|
| Apps y servicios cuyo gasto coincide con el informe de Android | 185 de 185 |
| Aviso cuando vuelve una app, con Sereno abierta o de fondo | 2 s |
| El mismo aviso si el sistema cerró Sereno | Depende de HyperOS; todavía se está midiendo |
| Tamaño de la descarga | 23,4 MB |

Los mAh son una estimación de Android: sirven para comparar apps entre sí, no como medida exacta.

## Qué no toca

- **Nada sale del celular.** No hay cuenta, ni anuncios, ni telemetría. Solo se conecta a GitHub cuando
  tocas "Buscar actualización", y no envía datos.
- **No quita ni cierra nada por su cuenta.** Hoy solo informa.
- **No lee tus mensajes, contactos, fotos ni notificaciones.** De cada app le interesan el nombre, los
  permisos y lo que gasta.

## Instalación

Hace falta un Redmi Note 13 Pro con Android 16. En otros celulares no está probada.

1. Descarga `sereno.apk` de la [última versión](https://github.com/TheShimmyXD/Sereno/releases/latest)
   y ábrelo en el celular.
2. Android solo deja dar por cable los tres permisos con que se lee la batería. Es una sola vez, desde
   un computador con [`adb`](https://developer.android.com/tools/adb) y la depuración USB encendida:

```bash
adb shell pm grant com.jacck.guardian android.permission.DUMP
adb shell pm grant com.jacck.guardian android.permission.BATTERY_STATS
adb shell pm grant com.jacck.guardian android.permission.PACKAGE_USAGE_STATS
```

Al terminar, apaga la depuración USB.

### Actualizar

En la app, al final de la pestaña Hoy, toca **Buscar actualización**. Sereno descarga la versión nueva,
comprueba que lleve la misma firma y Android pregunta antes de instalarla.

Huella SHA-256 del certificado con que se firma cada versión:

```
4f89e525d5442cc31c33409e537df8c040a7f672651252641623cc7095133248
```

### Desinstalar

Como cualquier otra app. Los permisos se van con ella.

## Cómo está hecha

En Kotlin y Jetpack Compose. El código todavía no está publicado aquí. Los cambios de cada versión, en
[`CHANGELOG.md`](CHANGELOG.md).

Android es una marca de Google; Redmi y HyperOS, de Xiaomi. Este proyecto es independiente y no tiene
relación con ninguna de las dos.
