# Sereno

El vigilante nocturno de tu celular. Sereno muestra qué apps gastan batería de fondo, avisa si vuelve
una app que ya habías quitado y dice cuánta capacidad le queda a la batería, con cifras del propio
sistema.

- **Sin root** y sin anuncios.
- **Nada sale del celular.** Solo se conecta a GitHub cuando tocas "Buscar actualización", y no envía
  datos.

## Para qué celular es

Redmi Note 13 Pro con Android 16 y HyperOS 3. No está probado en ningún otro.

## Instalar

1. Descarga `sereno.apk` de la [última versión](../../releases/latest) y ábrelo en el celular.
2. Para leer el gasto de batería hacen falta tres permisos que Android solo deja dar una vez, desde un
   computador con `adb`:

```
adb shell pm grant com.jacck.guardian android.permission.DUMP
adb shell pm grant com.jacck.guardian android.permission.BATTERY_STATS
adb shell pm grant com.jacck.guardian android.permission.PACKAGE_USAGE_STATS
```

## Actualizar

En la app, al final de la pestaña Hoy: "Buscar actualización". Descarga la versión nueva, comprueba que
lleve la misma firma y Android pregunta antes de instalarla. Los datos y los permisos se conservan.

Huella SHA-256 del certificado con que se firma:

```
4f89e525d5442cc31c33409e537df8c040a7f672651252641623cc7095133248
```

## Código

Todavía no está publicado aquí.
