<p align="center"><img src="icono.png" width="128" alt="AstroRevela"></p>

# AstroRevela

Apilado y procesado de astrofotografía con los mínimos botones posibles, para **Windows y Mac**.
Muestra lo que captó tu cámara, con sus colores reales: sin paletas inventadas ni detalle
inventado (la IA, StarNet y DeepSNR, solo se usa si tú la eliges).

## Descargar

👉 **[Descargar la última versión](../../releases/latest)** y elige el archivo de tu ordenador:

| Ordenador | Archivo |
|---|---|
| Windows 10 / 11 (64 bits) | `AstroRevela-Setup-X.Y.Z.exe` |
| Mac con procesador Intel | `AstroRevela-X.Y.Z-Mac-Intel.dmg` |
| Mac con chip Apple (M1, M2, M3…) | `AstroRevela-X.Y.Z-Mac-Apple.dmg` |

En el Mac, mira  → **Acerca de este Mac**: pone «Procesador … Intel» o «Chip Apple M…».
La versión para Mac necesita **macOS 14 Sonoma o posterior**.

## 🧪 Beta abierta: gran campo y Vía Láctea

Hay una **versión de pruebas** con el nuevo modo **«Gran campo / paisaje»** para fotos de la Vía
Láctea con paisaje (trípode fijo o tracker): horizonte automático, Vía Láctea protegida al quitar
la contaminación lumínica, pincel para corregir la separación cielo/suelo y automático completo.

- 👉 **[Ver las versiones](../../releases)**: la beta aparece marcada como **«Pre-release»** y sus
  archivos llevan **«Beta»** en el nombre (`AstroRevela-Beta-Setup-….exe`,
  `AstroRevela-Beta-…-Mac-Intel.dmg` / `-Mac-Apple.dmg`).
- Se instala **aparte**: puedes tener AstroRevela y AstroRevela Beta a la vez. Cada una guarda sus
  propios ajustes y solo se avisa de sus propias actualizaciones. La versión normal **nunca** se
  cambia sola a la beta.
- Puede tener fallos. Si encuentras alguno: **Ayuda → Crear informe de error**.
- Cuando todo esté bien, el modo pasará a la versión normal y la beta desaparecerá.

## Instalar en Windows

1. Abre el archivo `AstroRevela-Setup-….exe` que has descargado.
2. Si Windows muestra **«Windows protegió su PC»**, pulsa **«Más información»** y después
   **«Ejecutar de todas formas»**. Aparece porque el programa no tiene firma digital de pago;
   es normal en programas pequeños.
3. Pulsa **Siguiente** e **Instalar**. No hace falta instalar Python ni nada más, y no pide
   permisos de administrador.
4. AstroRevela queda en el menú Inicio (y en el escritorio, si lo marcaste).

**Actualizaciones:** al abrirse, AstroRevela avisa si hay una versión nueva y la instala con un
clic. También puedes buscarla en **Ayuda → Buscar actualizaciones**.

## Instalar en Mac

1. Abre el `.dmg` y arrastra **AstroRevela** a **Aplicaciones**.
2. La primera vez, macOS avisa de que no puede comprobar el desarrollador: AstroRevela es
   gratuito y no está firmado con una cuenta de pago de Apple.
   - **macOS 15 Sequoia o posterior:** intenta abrirla una vez; luego ve a **Ajustes del Sistema →
     Privacidad y seguridad**, baja hasta el final y pulsa **«Abrir igualmente»**.
   - **macOS 14 Sonoma:** en Aplicaciones, clic derecho (o Control + clic) sobre AstroRevela →
     **Abrir** → **Abrir**.
   - Si aun así no abre, en el Terminal: `xattr -dr com.apple.quarantine /Applications/AstroRevela.app`
3. Solo hace falta la primera vez. Al actualizar, AstroRevela descarga el `.dmg` nuevo y lo abre:
   arrastra otra vez AstroRevela a Aplicaciones y acepta sustituirla.

## Lo que necesita AstroRevela (se instala con un botón)

Al abrirse, si falta algo, AstroRevela muestra la ventana **«Lo que necesita AstroRevela»** con:
**ASTAP** (sitúa la imagen en el cielo), las bases de estrellas **D50** y **V50**, las **curvas de
sensores** y los **espectros Gaia**. Pulsa **«⬇ Instalar lo que falta»** y se descarga e instala
todo de uno en uno, sin hacer nada más, viendo qué hace, el porcentaje y el tiempo que queda.
Si se corta, continúa donde se quedó. También está en **Ayuda → Comprobar lo necesario**.

Espectros Gaia: puedes elegir bajarlos **solo cuando una imagen los necesite** (recomendado: se
descargan solos después de que ASTAP reconozca la zona del cielo), **todos**, o los de tu
**hemisferio**.

## Uso rápido

1. Pon tus tomas en una carpeta (lights, darks, flats y bias, en subcarpetas o juntas).
2. Abre AstroRevela, elige la carpeta y pulsa **⚡ Procesar automáticamente**.
3. El resultado se guarda en la carpeta `AstroRevela` dentro de tu sesión, con el nombre del
   objeto: `NGC7822_auto.tif`, `NGC7822_auto.jpg`… y un archivo `_decisiones.txt` que explica
   qué ha elegido y por qué.
4. Si quieres, retoca a mano en los pasos 5 y 6 y exporta (se guarda como `…_manual`).
5. ¿Quieres cambiar algo de los pasos 1 a 4 (apilado, correcciones, estirado, estrellas)? Cámbialo y
   pulsa **«↻ Recalcular con mis cambios»**: lo tuyo queda fijado y el automático recalcula el resto.
   **«Soltar mis cambios»** vuelve al automático puro.

¿Ya tienes la imagen apilada en otro programa (Siril, DeepSkyStacker, ASIAIR…)? Pulsa
**«⚡ Procesar automáticamente una imagen ya apilada»** (paso 1 o menú Archivo), elige el FITS o
TIFF y AstroRevela hace todo lo demás solo. El resultado queda en una carpeta `AstroRevela` junto a
la imagen.

El modo automático no necesita que elijas nada: detecta la cámara, el sensor y el filtro (por la
cabecera de las fotos), instala lo que falte y usa todo lo disponible. Los deslizantes solo cambian
con la rueda del ratón después de pulsar sobre ellos.

## Color espectrofotométrico (opcional, el más fiel)

En el modo automático se aplica solo. A mano: en el paso **2 · Corregir**, después de
**«Resolver posición»**, pulsa **«Aplicar color espectrofotométrico»**; si faltan espectros de esa
zona, se descargan solos y se aplica. El sensor se detecta solo a partir de la cámara; si no se
reconoce, se usa la V50.

Datos de la misión Gaia (ESA/DPAC). Extracto de espectros del equipo de Siril (CC BY 4.0) y base
de curvas SPCC de Siril.

## Otras cosas útiles

- **Paso 5 · Limpiar el cielo de fondo**: limpia el grano del cielo donde no hay nebulosa (el
  automático lo ajusta para que no se vea ni ampliando).
- **◐ Antes / después** (o tecla **A**): compara al instante el apilado sin tocar con el resultado.
- **StarNet y DeepSNR** (IA, opcionales, de [StarNet Software](https://starnetastro.com/)): la primera
  vez que pulses el automático te pregunta si quieres usarlas. Si las eliges y no las tienes,
  AstroRevela las descarga de su web oficial, comprueba que llegan enteras y las instala sola. Son
  gratuitas y tienen sus propias condiciones de uso. Se cambia en los pasos **Corregir** (DeepSNR) y
  **Separar** (StarNet).
- **Copias para compartir**: el automático guarda también `…_redes.jpg` (2048 px, con tu firma
  discreta si la pones en el paso 7) y `…_etiquetada.jpg` con los objetos del campo (M, NGC, IC,
  Sh2, LBN, LDN, Barnard, vdB, Ced).
- **Archivo → Comparar versiones…**: ve lado a lado `_auto`, `_auto_2`, `_manual`… con zoom
  sincronizado. No tiene descarga
  directa: <https://www.starnetastro.com/cli-tools/starnet/>.
- **Archivo → Procesar varias carpetas (lote)**: procesa todas las sesiones de una carpeta seguidas.

## Beta testers: si algo falla

1. En AstroRevela, ve a **Ayuda → Crear informe para Roberto** y escribe en dos líneas qué
   estabas haciendo.
2. Se guarda en tu escritorio un archivo `AstroRevela-informe-….zip` (pequeño, **sin tus
   imágenes**).
3. Envíaselo a Roberto por **WhatsApp** o por correo a **rofear+astrorevela@gmail.com**
   (el botón «Escribir correo» lo deja preparado; solo tienes que adjuntar el zip).

---

© Roberto Ferrando. Todos los derechos reservados. Ver [LICENSE.txt](LICENSE.txt).
