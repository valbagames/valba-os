# Repositorio VALBA OS

Repositorio APT propio y firmado de VALBA OS. La capa VALBA (barra/menú,
paneles, configuración, Valba Sound, Wi-Fi, fondos) se actualiza desde aquí,
sin depender de la distro base para lo nuestro. La base sigue recibiendo sus
actualizaciones de seguridad normales.

Web y repositorio online: https://valbagames.github.io/valba-os/
Código: https://github.com/valbagames/valba-os

## Principio VALBA OS: siempre ligera

Orden de Alfredo (22 dic 2026): en este repositorio siempre mantendremos la
configuración ligera para la distribución, porque nos caracterizaremos en
eso. Toda versión nueva debe cumplir:

- Sin dependencias pesadas nuevas si se puede evitar; nada de Electron.
- Animaciones suaves cortas que solo consumen al abrir/cerrar, cero en reposo.
- Sin blur en tiempo real ni servicios residentes innecesarios.
- Medir RAM de la barra/paneles antes de publicar y no subir el consumo
  sin una ganancia clara para Alfredo.
- Iconos y fondos optimizados, paquetes pequeños.

## Paquetes (versión 1.0.4)

- `valba-os` — metapaquete completo
- `valba-escritorio` — barra de inicio bonita, menú conceptual, paneles
  (calendario, ajustes rápidos, fondos, recursos) y Centro de actualizaciones
- `valba-configuracion` — VALBA OS Configuración
- `valba-sound` — Valba Sound (volumen, ecualizador, patchbay de nodos)
- `valba-wifi` — panel Wi-Fi VALBA OS
- `valba-fondos` — 20 fondos VALBA OS / Valdorian
- `valba-captura` — Valba Captura: selecciona área, dibuja, copia o guarda (Impr Pant)
- `valba-store` — Valba Store: tienda visual con pestañas Tienda / Mis aplicaciones / Flatpak

Se instalan en `/usr/share/valba-os/` con lanzadores en `/usr/bin/valba-*`.
En la PC de Alfredo, `~/.local/bin/valba-*` apunta a `/usr/bin/valba-*`
(con respaldo de la capa de usuario), así cada actualización del
repositorio se ve al cerrar sesión y volver a entrar.

## Llave de firma — respaldar

- La llave privada de firma **nunca se publica** en este repositorio.
- Pública: `valba-os-key.asc` y `valba-os-key.gpg` en la raíz.

## Publicar una versión nueva (para Muse)

1. Mejorar el código en `~/workspace/valba-os/valba-*.py`
   (sin texto visible de marcas ajenas, solo VALBA OS).
2. Construir y firmar:
   ```bash
   VERSION=1.0.4 bash ~/workspace/valba-os/repo/build-repo.sh
   ```
   Eso crea los `.deb` en `repo/public/pool/main/`, regenera
   `Packages`, `Release` e `InRelease` firmados.
3. Publicar el contenido de `repo/public/` en el alojamiento del
   repositorio (GitHub Pages del repo `valba-os` o Cloudflare Pages),
   manteniendo las rutas `dists/`, `pool/`, `valba-os-key.*`, `index.html`.
4. Verificar desde la PC de Alfredo:
   ```bash
   sudo apt update
   apt-cache policy valba-os
   ```
   Debe mostrar la versión nueva como candidata.
5. Alfredo actualiza desde **Ajustes rápidos → Actualizaciones →
   Actualizar VALBA OS**, o con `sudo apt install valba-os`.

## Conectar una PC VALBA OS al repositorio

```bash
sudo install -m 644 valba-os-key.gpg /usr/share/keyrings/valba-os.gpg
echo "deb [signed-by=/usr/share/keyrings/valba-os.gpg] URL_DEL_REPOSITORIO stable main" \
  | sudo tee /etc/apt/sources.list.d/valba-os.list
sudo apt update
sudo apt install valba-os
```

Mientras el repositorio no esté publicado online, la PC de Alfredo usa el
mismo repositorio por archivo local en
`/home/radamanthys/.local/share/valba-os/repo` con la línea
`deb [signed-by=/usr/share/keyrings/valba-os.gpg] file:/home/radamanthys/.local/share/valba-os/repo stable main`.
Al publicarlo, solo cambia esa URL por la online.


## Valba Store: cómo agregar una aplicación nueva

Para Alfredo, en simple: dime el nombre de la aplicación y yo la agrego.
Para Muse, el camino es este:

1. **App libre que ya existe en los repositorios base** (la forma rápida):
   verifica en la PC que existe con `apt-cache policy NOMBRE`, y agrega una
   línea a `CATALOG` en `~/workspace/valba-os/valba-store.py` con nombre,
   paquete, categoría, descripción corta en español, icono VALBA, color,
   comando para abrirla y peso (Ligera / Media / Pesada: avisa antes).
   No inventes calificaciones ni descargas.
2. **App propia VALBA o juego propio**: se empaqueta como `.deb` propio
   `valba-NOMBRE` en `build-repo.sh` (como `valba-store`), entra al
   metapaquete solo si es parte del sistema; los juegos van como paquete
   opcional separado para mantener la distro ligera.
3. **Flatpak**: no hay que empaquetar nada. La pestaña Flatpak de Valba
   Store lista Flathub real con caché ligera en
   `~/.cache/valba-store/flatpak.txt`; los destacados viven en
   `FLAT_FEATURED` en `valba-store.py`.
4. Sube la versión parche y construye firmado:
   `VERSION=1.0.3 bash ~/workspace/valba-os/repo/build-repo.sh`
5. Publica `repo/public/` (GitHub Pages del repo `valba-os`) y verifica en
   la PC: `sudo apt update && apt-cache policy valba-store`.
6. Alfredo actualiza desde Ajustes rápidos → Actualizaciones, y la app
   nueva aparece en Valba Store.

Regla de oro: si la app es pesada, se avisa antes de agregarla.
VALBA OS se caracteriza por ser ligera.

## Agregar una aplicación manualmente

1. Di el nombre de la aplicación que quieres en Valba Store.
2. Se verifica que existe, que es ligera y se prueba.
3. Entra al catálogo o se empaqueta como `.deb` firmado en `pool/main/`,
   se regeneran `dists/` firmados y se sube una versión nueva.
4. Tu PC la recibe sola con el Centro de actualizaciones VALBA OS.

No basta pegar un archivo suelto: sin firma e índice, apt lo rechaza
por seguridad. La versión 1.0.4 incluye Valba Store, figuritas
transparentes y barra delgada de 40 px.
