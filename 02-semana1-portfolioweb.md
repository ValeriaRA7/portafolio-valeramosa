---
layout: default
title: Cómo lo hice
nav_order: 2
---

# Cómo lo hice

En esta sección documento cómo construí y personalicé el portafolio a partir de una plantilla de GitHub Pages. Incluyo el proceso que seguí para crear mi repositorio, editar los archivos, publicar el sitio y adaptar su apariencia.

Para esta parte tomé como guía la explicación y el material del profesor Huber Giron. **Las capturas de Fork, Codespaces, configuración y publicación que aparecen en esta sección pertenecen a su tutorial**, por lo que se incluyen como material de referencia.

> **Tutorial completo del profesor:** [Publicar en GitHub Pages](https://hubergiron.github.io/portafolio-just-the-docs/01-publicar-en-github-pages/). Ahí se explican con más detalle los conceptos y las alternativas del procedimiento.

## 1. Crear mi proyecto en GitHub

Para empezar utilicé un repositorio que ya venía como plantilla. Esto me permitió partir de una estructura que ya tenía configurados los archivos necesarios para publicar el sitio, en lugar de crear todo desde cero.

El repositorio original fue [portafolio-just-the-docs](https://github.com/HuberGiron/portafolio-just-the-docs).

### Hacer un Fork del repositorio

La opción que utilicé fue **Fork**. Esta función crea una copia del repositorio original en mi propia cuenta de GitHub.

1. Abrí el repositorio plantilla.
2. Hice clic en **Fork**, en la parte superior derecha.
3. Configuré el propietario y el nombre del repositorio.
4. Seleccioné **Create fork** para crear la copia.

![Captura del botón Fork en el repositorio del profesor](WhatsApp%20Image%202026-12-03%20at%2022.20.07.jpeg)

*Figura 1. Opción Fork en el repositorio original. Captura del tutorial del profesor.*

Al terminar, tuve una copia del proyecto en mi cuenta: [ValeriaRA7/portafolio-valeramosa](https://github.com/ValeriaRA7/portafolio-valeramosa).

## 2. Abrir el proyecto con Codespaces

Después de tener mi repositorio, utilicé **GitHub Codespaces** para editar los archivos desde el navegador. Codespaces abre un entorno parecido a Visual Studio Code, sin tener que instalar el editor en la computadora.

Dentro del repositorio seleccioné:

**Code → Codespaces → Create codespace on main**

![Captura de creación de Codespace](WhatsApp%20Image%202026-12-03%20at%2022.20.08.jpeg)

*Figura 2. Menú de Codespaces y opción para crear un entorno desde la rama main. Captura del tutorial del profesor.*

Cuando terminó de iniciar, pude abrir y modificar los archivos del proyecto desde el editor.

## 3. Configurar el archivo `_config.yml`

Una vez dentro de Codespaces, abrí el archivo `_config.yml`. Este archivo contiene la configuración general del sitio, incluida la dirección desde la que se publica y la ruta del repositorio.

Las líneas que se deben adaptar son:

```yaml
url: "https://TU_USUARIO.github.io"
baseurl: "/TU_REPO"
```

En mi caso, los valores corresponden a mi usuario y al nombre de mi repositorio:

```yaml
url: "https://valeriara7.github.io"
baseurl: "/portafolio-valeramosa"
```

Es importante que `baseurl` coincida exactamente con el nombre del repositorio para que los enlaces y los estilos del sitio se carguen correctamente.

## 4. Guardar los cambios con Commit y Push

Después de editar los archivos, utilicé la sección **Source Control** de Codespaces para registrar y subir los cambios.

El proceso consiste en:

1. Revisar los archivos modificados en **Source Control**.
2. Escribir un mensaje que describa los cambios.
3. Seleccionar **Commit** para guardar una versión de los cambios en el historial.
4. Utilizar **Sync Changes** o **Push** para enviar esos cambios al repositorio de GitHub.

![Captura de Source Control y edición de _config.yml](WhatsApp%20Image%202026-12-03%20at%2022.20.08%20(1).jpeg)

*Figura 3. Ejemplo de un archivo modificado y el panel Source Control para registrar los cambios. Captura del tutorial del profesor.*

El **commit** guarda los cambios en el historial del proyecto; el **push** los envía al repositorio remoto. Después de subirlos, GitHub puede iniciar automáticamente el proceso de construcción y publicación del sitio.

## 5. Activar GitHub Pages

Para que el repositorio pudiera verse como una página web, entré a la configuración del repositorio en GitHub:

**Settings → Pages**

En **Build and deployment** seleccioné:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

Después guardé la configuración. GitHub Pages utiliza esa rama y carpeta como fuente para publicar el sitio.

![Captura de la configuración de GitHub Pages](WhatsApp%20Image%202026-12-03%20at%2022.20.08%20(2).jpeg)

*Figura 4. Configuración de GitHub Pages desde Settings → Pages. Captura del tutorial del profesor.*

La dirección de un sitio de este tipo sigue normalmente esta estructura:

`https://TU_USUARIO.github.io/TU_REPO/`

Mi portafolio está publicado en:

[https://valeriara7.github.io/portafolio-valeramosa/](https://valeriara7.github.io/portafolio-valeramosa/)

## 6. Verificar que el sitio se publicó correctamente

Después de activar Pages, revisé la pestaña **Actions** del repositorio. Ahí aparece el flujo automático llamado **pages build and deployment**, que construye y publica el sitio.

Para comprobar que terminó correctamente, hay que esperar a que la ejecución aparezca en verde con el estado **Success**. Después se puede regresar a **Settings → Pages** y abrir la dirección publicada.

![Captura de GitHub Actions con publicación exitosa](WhatsApp%20Image%202026-12-03%20at%2022.20.08%20(3).jpeg)

*Figura 5. Ejecución exitosa del flujo pages build and deployment. Captura del tutorial del profesor.*

Una vez que la publicación termina, los cambios que se suban al repositorio pueden reflejarse en el sitio después de que se complete una nueva ejecución.

## 7. Personalizar el footer y los colores de la página

Cuando la estructura principal ya estaba lista, también quise personalizar la apariencia de mi portafolio para que tuviera un estilo más propio. Para eso modifiqué dos archivos: `_includes/footer_custom.html` y `assets/css/custom.css`.

### Cambiar el nombre y el texto del footer

El footer es la parte que aparece al final de la página. Ahí se puede mostrar información como el copyright, el nombre de quien creó el sitio, la licencia y la fecha de última modificación.

Para cambiarlo, abrí la carpeta `_includes` y después el archivo:

`_includes/footer_custom.html`

Dentro de ese archivo busqué el texto del copyright y sustituí el nombre de la plantilla por mi nombre: **Valeria Ramos Acevedo**. También ajusté el texto de la licencia y la etiqueta de última modificación.

Un ejemplo de cómo queda esa parte es:

```html
<p class="custom-footer__copy">
  Copyright &copy; 2026 Valeria Ramos Acevedo.
  This work is licensed under
  <a href="https://creativecommons.org/licenses/by/4.0/">
    CC BY 4.0
  </a>.
</p>
```

Lo importante es editar el texto dentro del archivo sin borrar las etiquetas HTML que organizan el footer.

### Cambiar los colores de la página

Para modificar los colores utilicé el archivo:

`assets/css/custom.css`

CSS es el lenguaje que controla la apariencia de una página web, por ejemplo, sus colores, fondos, tamaños de letra y espacios.

En lugar de cambiar cada elemento por separado, agregué reglas al final del archivo para sobrescribir los estilos originales de la plantilla. Elegí una paleta de **negro y verde bosque**, con texto claro para que fuera fácil de leer.

Estos son algunos de los colores principales que utilicé:

| Elemento | Color | Código HEX |
| :-- | :-- | :-- |
| Fondo principal | Negro muy oscuro | `#080B09` |
| Menú lateral | Verde casi negro | `#0D1B12` |
| Superficies | Verde oscuro | `#101812` |
| Títulos | Verde claro | `#A5D6B5` |
| Enlaces | Verde | `#72B88C` |
| Texto | Gris claro | `#E2E9E3` |

Por ejemplo, una regla sencilla para cambiar el fondo y el color del texto es:

```css
body {
  background-color: #080B09;
  color: #E2E9E3;
}
```

Agregué reglas más específicas para que el fondo también cambiara en el contenido, el encabezado y la barra lateral. En algunas partes utilicé `!important` para que los nuevos colores tuvieran prioridad sobre los estilos de Just the Docs.

### Guardar y publicar los cambios

Después de modificar los dos archivos, guardé los cambios y los subí a GitHub con el mismo proceso:

1. `git add .` para preparar los archivos modificados.
2. `git commit -m "Personaliza footer y colores"` para guardar los cambios.
3. `git push origin main` para enviarlos al repositorio.

Cuando GitHub Pages terminó de actualizarse, pude ver el footer con mi nombre y la nueva combinación de negro y verde en el sitio.

Así pude adaptar la plantilla original a una apariencia más personal sin tener que modificar toda la estructura del proyecto.

---

**Material de referencia:** esta sección se elaboró siguiendo la guía del profesor Huber Giron: [Publicar en GitHub Pages](https://hubergiron.github.io/portafolio-just-the-docs/01-publicar-en-github-pages/). Las capturas de las figuras 1 a 5 también pertenecen a ese material.
