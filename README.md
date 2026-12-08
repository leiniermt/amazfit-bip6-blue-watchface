# Blue Pulse — Amazfit Bip 6

Proyecto inicial de esfera Zepp OS para Amazfit Bip 6 (390 × 450 px).

## Diseño
- Fondo negro con detalles azul eléctrico y blanco.
- Columna izquierda: día de la semana, frecuencia cardíaca y batería.
- Lado derecho: hora digital y segundos.

La hora, los segundos, las pulsaciones y la batería usan widgets nativos de Zepp OS. El día se presenta mediante recursos gráficos en español.

## Generar los recursos
Requiere Python 3 y Pillow:

```sh
pip install pillow
python tools/gen_assets.py
```

## Compilar
Requiere Node.js y Zeus CLI:

```sh
npm install --global @zeppos/zeus-cli
zeus build
```

El paquete `.zab` debería generarse en `dist/`.

## Instalación de prueba
Con el reloj emparejado en Zepp, activa el modo desarrollador desde los ajustes de la app Zepp. Inicia sesión en Zeus CLI con la misma cuenta y ejecuta `zeus preview`; escanea el QR desde el apartado Developer Mode del Bip 6.

**Estado:** fuente inicial, no compilada ni probada en un reloj físico. La compatibilidad final de los widgets y el aspecto deben verificarse en el Bip 6 antes de darla por terminada.
