<p align="center"><img src="icono.png" width="128" alt="AstroRevela"></p>

# AstroRevela

Apilado y procesado de astrofotografía con los mínimos botones posibles, para Windows.
Muestra lo que captó tu cámara, con sus colores reales: sin paletas inventadas ni IA que
cree detalle.

## Descargar

👉 **[Descargar la última versión](../../releases/latest)** → archivo `AstroRevela-Setup-X.Y.Z.exe`

## Instalar

1. Abre el archivo `AstroRevela-Setup-….exe` que has descargado.
2. Si Windows muestra **«Windows protegió su PC»**, pulsa **«Más información»** y después
   **«Ejecutar de todas formas»**. Aparece porque el programa no tiene firma digital de pago;
   es normal en programas pequeños.
3. Pulsa **Siguiente** e **Instalar**. No hace falta instalar Python ni nada más, y no pide
   permisos de administrador.
4. AstroRevela queda en el menú Inicio (y en el escritorio, si lo marcaste).

**Actualizaciones:** al abrirse, AstroRevela avisa si hay una versión nueva y la instala con un
clic. También puedes buscarla en **Ayuda → Buscar actualizaciones**.

## Recomendado: ASTAP y sus bases de estrellas

Para situar la imagen en el cielo, poner los nombres de los objetos y calibrar el color con
estrellas reales sin internet, instala **ASTAP** con la base **D50** (o la adecuada a tu campo)
y la base de color **V50** desde <https://www.hnsky.org/astap.htm>.
AstroRevela comprueba si están y, si faltan, te lleva a esa página.

## Uso rápido

1. Pon tus tomas en una carpeta (lights, darks, flats y bias, en subcarpetas o juntas).
2. Abre AstroRevela, elige la carpeta y pulsa **⚡ Procesar automáticamente**.
3. El resultado se guarda en la carpeta `AstroRevela` dentro de tu sesión, con el nombre del
   objeto: `NGC7822_auto.tif`, `NGC7822_auto.jpg`… y un archivo `_decisiones.txt` que explica
   qué ha elegido y por qué.
4. Si quieres, retoca a mano en los pasos 5 y 6 y exporta (se guarda como `…_manual`).

## Color espectrofotométrico (opcional, el más fiel)

En el paso **2 · Corregir** puedes calibrar el color con el **espectro real de cada estrella**
(Gaia DR3) y las **curvas de tu sensor**, sin internet. Hacen falta dos descargas gratuitas del
equipo de Siril; el botón **«Dónde descargar»** de AstroRevela te dice qué archivos necesita tu
imagen:

1. **Espectros de Gaia** (`siril_cat1_healpix8_xpsamp_N.dat.bz2`; AstroRevela los descomprime solo):
   <https://doi.org/10.5281/zenodo.13880498> — solo las zonas del cielo que fotografías.
2. **Curvas de sensores y filtros** (`siril-spcc-database`):
   <https://gitlab.com/free-astro/siril-spcc-database> — si tienes Siril 1.4, ya está en tu PC.

Datos de la misión Gaia (ESA/DPAC). Extracto de espectros del equipo de Siril (CC BY 4.0) y base de curvas SPCC de Siril.

## Otras cosas útiles

- **◐ Antes / después** (o tecla **A**): compara al instante el apilado sin tocar con el resultado.
- **StarNet**: si tienes StarNet2 o StarNet++ instalado, AstroRevela lo encuentra y lo usa solo.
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
