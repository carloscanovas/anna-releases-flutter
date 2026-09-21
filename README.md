# anna-releases-flutter

Canal de distribución OTA de la **línea Flutter** del Dispositivo Anna (el kiosk
lo pinta `flutter-pi` sobre KMS, sin navegador).

La línea Chromium tiene su propio canal en
[`anna-releases`](https://github.com/carloscanovas/anna-releases). **No se
cruzan**: cada tarball declara su línea en un fichero `LINE`, y el instalador de
la Pi lo compara con el suyo antes de sustituir nada. Cambiar de línea es
reprovisionar, no actualizar.

Este repo es **público a propósito**: las Pi descargan el manifest y los
tarballs sin credenciales. Lo que garantiza que una actualización es legítima no
es que nadie vea el fichero, sino la **firma minisign** — la misma clave que
firma la línea Chromium.

## Qué hay aquí

- `manifest.json` — lo que consulta el updater de cada Pi. A diferencia del
  canal Chromium, una release tiene **un artefacto por CPU** (`pi4`, `pi5`,
  `generic`): el kiosk es código AOT arm64 afinado por placa.
- `anna.pub` — clave pública minisign para verificar las firmas.
- `notes/` — notas de cada versión.
- **GitHub Releases** — los tarballs firmados, uno por CPU.

Todo lo publica `scripts/release/release.sh` desde el repo de código; nada de
esto se edita a mano.
