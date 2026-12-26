<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/cabecera-dark.png">
    <img src="docs/cabecera-light.png" alt="Sereno: dice qué gasta batería de fondo y qué apps vuelven, sin root y sin que nada salga del celular">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/TheShimmyXD/Sereno/releases/latest"><img src="https://img.shields.io/github/v/release/TheShimmyXD/Sereno?label=versi%C3%B3n&color=1F5266" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Android-15%20y%2016-1F5266" alt="Android 15 y 16">
  <img src="https://img.shields.io/badge/HyperOS-2%20y%203-1F5266" alt="HyperOS 2 y 3">
</p>

El sereno era el vigilante nocturno que rondaba mientras todos dormían. Este hace lo mismo en el
celular: dice qué apps gastan batería de fondo, quita las que el fabricante vuelve a instalar y, si se lo
pides, no deja que entre ninguna nueva. Sin root, y el computador solo hace falta una vez, para el candado.
Las cifras salen del propio Android; no promete acelerar nada ni limpia la memoria.

*Los datos de la imagen son inventados.*

## Qué hace y qué no, todavía

| | Hoy | Todavía no |
|---|---|---|
| **Batería** | Gasto de fondo de cada app, capacidad que queda y ciclos de carga | La gráfica del desgaste en el tiempo |
| **Gasto raro** | Guarda el gasto diario de cada app | Avisar: necesita siete días de datos para comparar cada app consigo misma |
| **Apps que vuelven** | Quita y devuelve las 15 de su lista. Si vuelve una que quitaste, la quita sola | Elegir otras apps para esa lista |
| **Candado** | Con una clave, deja solo las apps de hoy y tapa Play Store | Impedir que se detenga Sereno a la fuerza desde Ajustes |
| **Rastreadores** | Dice qué apps los traen y les restringe el segundo plano, salvo bancos, autenticadores y mensajería | |
| **Audio y video** | Dice qué formatos no abren en VLC y lo corrige | |
| **Quién manda** | Qué apps pueden instalar otras sin preguntar, saltarse el ahorro de batería o dibujar encima | Cambiarlo desde la app |
| **Sistema** | Una foto diaria, para decir qué cambió al actualizarse HyperOS | Probarlo con una actualización real |

## El candado, para quien instala sin querer

Pensado para el celular de una persona mayor o de cualquiera que toque "Instalar" en un anuncio. En **Ajustes ->
Congelar apps** escribes una clave y, desde ahí, Play Store queda tapada por una pantalla que dice que no
pasa nada.

- **La clave vale una sola visita.** Al salir de la tienda, minimizarla o apagar la pantalla, se tapa otra vez.
- **No necesita Wi-Fi ni computador** para vigilar, y tras reiniciar arranca antes del PIN.
- **Las apps que ya estaban no se tocan,** tampoco cuando se actualizan.
- **Si algo entra por otro lado, avisa.** Con Wi-Fi y Sereno emparejada, además lo quita sola; esa parte
  todavía no se ha probado en un celular.
- **Apunta la clave.** Sereno guarda su huella, no la clave: si se pierde, hay que borrar los datos de Sereno.

No es infalible: quien detenga Sereno a la fuerza en Ajustes quita el candado hasta que se abra otra vez, y
recién encendido el celular la tienda puede verse unos dos segundos.

## Cifras medidas

En un Redmi Note 13 Pro con HyperOS 3.0.308, el 2026-12-25; el candado, en un Galaxy A27 con One UI 8.5, el
2026-12-26.

| Medida | Valor |
|---|---|
| Apps y servicios cuyo gasto coincide con el informe de Android | 185 de 185 |
| Aviso cuando vuelve una app, con Sereno abierta o de fondo | 2 s |
| El mismo aviso si el sistema cerró Sereno | Depende de HyperOS; todavía se está midiendo |
| Tiempo que la depuración queda abierta en una orden sencilla | 1,6 a 1,8 s |
| El candado tapa la tienda al salir de ella, minimizarla o apagar la pantalla | 3 de 3 |
| Lo que tarda el candado en volver tras poner el PIN | Menos de 1 s; antes de la 0.9.9, 58 s |
| Tamaño de la descarga | 23,9 MB |

Los mAh son una estimación de Android: sirven para comparar apps entre sí, no como medida exacta.

## Qué no toca

- **Nada sale del celular.** No hay cuenta, ni anuncios, ni telemetría. Solo se conecta a GitHub cuando
  tocas "Buscar actualización", y no envía datos.
- **No quita nada que no hayas decidido.** Sola, solo vuelve a quitar lo que ya quitaste con ella, o lo que
  entre con el candado puesto. No toca las piezas del sistema ni las apps de mensajería más usadas, y lo que
  quita de su lista se puede devolver.
- **No deja el celular abierto.** Enciende la depuración inalámbrica solo mientras da una orden, y después la
  deja como estaba.
- **No lee tus mensajes, contactos, fotos ni notificaciones.** De cada app le interesan el nombre, los
  permisos y lo que gasta.

## Instalación

Funciona desde Android 14. Está probada en dos Redmi Note 13 Pro, con Android 15 y 16, y el candado en un
Galaxy A27 con Android 16. En otros celulares no se ha probado. En el Galaxy no lee la batería.

1. Descarga `sereno.apk` de la [última versión](https://github.com/TheShimmyXD/Sereno/releases/latest)
   y ábrelo en el celular.
2. Conéctate a un Wi-Fi y enciende las opciones de desarrollador.
3. En Sereno, **Ajustes -> Conexión sin cable -> Empezar**. Android muestra un código de seis cifras; escríbelo en la
   notificación de Sereno. Con eso se da sus propios permisos.
4. Si quieres, quita las apps de su lista en **Apps -> Quitar o devolver**, y toca **Corregir** en Hoy para que
   VLC abra la música y los videos.

Android olvida ese vínculo si pasa siete días sin usarse. Sereno lo renueva cada tres, si hay Wi-Fi.

### Para usar el candado

Pide además poder mostrarse encima de otras apps. Se da una vez, por cable, con
[`adb`](https://developer.android.com/tools/adb) y la depuración USB encendida. Si no vas a emparejar Sereno,
estas órdenes bastan:

```bash
adb shell pm grant com.jacck.guardian android.permission.DUMP
adb shell pm grant com.jacck.guardian android.permission.BATTERY_STATS
adb shell pm grant com.jacck.guardian android.permission.PACKAGE_USAGE_STATS
adb shell appops set com.jacck.guardian SYSTEM_ALERT_WINDOW allow
adb shell dumpsys deviceidle whitelist +com.jacck.guardian
```

Al terminar, apaga la depuración USB.

### Actualizar

En la app, en la pestaña Hoy, toca **Buscar actualización**. Sereno descarga la versión nueva,
comprueba que lleve la misma firma y Android pregunta antes de instalarla.

Huella SHA-256 del certificado con que se firma cada versión:

```
4f89e525d5442cc31c33409e537df8c040a7f672651252641623cc7095133248
```

### Desinstalar

Como cualquier otra app. Los permisos y el candado se van con ella; las apps que quitó siguen
quitadas: si quieres alguna, devuélvela antes desde Sereno.

## Cómo está hecha

En Kotlin y Jetpack Compose. El código todavía no está publicado aquí. Los cambios de cada versión, en
[`CHANGELOG.md`](CHANGELOG.md).

Android y Google Play son marcas de Google; Redmi y HyperOS, de Xiaomi; Galaxy y One UI, de Samsung. Este
proyecto es independiente y no tiene relación con ninguna de ellas.
