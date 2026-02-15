# 🚀 Guía Rápida: Subir InmoCloud a GitHub

## Método 1: Desde la Web (Más Fácil) ⭐

### Paso 1: Crear Repositorio

1. Ve a [github.com](https://github.com)
2. Inicia sesión (o crea cuenta si no tienes)
3. Haz clic en el botón verde "New" (arriba a la izquierda)
4. Rellena:
   - **Repository name**: `inmocloud`
   - **Description**: "App de gestión inmobiliaria"
   - **Public** (seleccionado)
   - ✅ **Add a README file** (marca esta casilla)
5. Haz clic en "Create repository"

### Paso 2: Subir el Archivo

1. En tu nuevo repositorio, haz clic en "Add file" → "Upload files"
2. Arrastra el archivo `index.html` a la página
3. Escribe en el cuadro de commit: "Agregar app InmoCloud"
4. Haz clic en "Commit changes"

### Paso 3: Activar GitHub Pages

1. En tu repositorio, haz clic en "⚙️ Settings" (arriba)
2. En el menú lateral izquierdo, busca "Pages" (bajo "Code and automation")
3. En **Source**, selecciona:
   - Branch: `main`
   - Folder: `/ (root)`
4. Haz clic en "Save"
5. **¡Espera 1-2 minutos!**
6. Refresca la página
7. Verás un mensaje verde con tu URL: `https://TU-USUARIO.github.io/inmocloud/`

### Paso 4: Probar la App

1. Haz clic en el enlace de tu app
2. Deberías ver InmoCloud funcionando
3. Guarda este enlace en favoritos
4. Compártelo con quien quieras

---

## Método 2: Desde Terminal (Para usuarios avanzados)

```bash
# 1. Crear carpeta y entrar
mkdir inmocloud
cd inmocloud

# 2. Copiar index.html a esta carpeta
# (arrastra el archivo a esta carpeta)

# 3. Inicializar git
git init
git add index.html
git commit -m "Initial commit: InmoCloud app"

# 4. Conectar con GitHub
git branch -M main
git remote add origin https://github.com/TU-USUARIO/inmocloud.git
git push -u origin main
```

Luego sigue el "Paso 3" del Método 1 para activar GitHub Pages.

---

## ✅ Verificación

Tu app está funcionando si:

- ✅ Puedes abrir la URL en el navegador
- ✅ Ves el diseño de InmoCloud
- ✅ Puedes agregar un cliente de prueba
- ✅ Los datos se guardan al recargar la página

---

## 📱 Usar en iPhone

### Agregar a Pantalla de Inicio:

1. Abre tu app en Safari: `https://TU-USUARIO.github.io/inmocloud/`
2. Toca el botón de **Compartir** (cuadrado con flecha hacia arriba)
3. Desplázate y selecciona **"Agregar a pantalla de inicio"**
4. Cambia el nombre a "InmoCloud" si quieres
5. Toca **"Agregar"**

¡Ahora tienes InmoCloud como una app en tu iPhone! 🎉

---

## 🔄 Actualizar la App

Si haces cambios al `index.html`:

### Desde la Web:

1. Ve a tu repositorio en GitHub
2. Haz clic en `index.html`
3. Haz clic en el icono del lápiz ✏️ (Edit)
4. Pega el nuevo código
5. Haz clic en "Commit changes"
6. **Espera 1-2 minutos** para que se actualice

### Desde Terminal:

```bash
cd inmocloud
# Edita el archivo index.html
git add index.html
git commit -m "Actualizar app"
git push origin main
```

---

## 🌐 Compartir tu App

Tu app está públicamente accesible en:

```
https://TU-USUARIO.github.io/inmocloud/
```

Puedes compartir este enlace con:
- Colegas inmobiliarios
- Clientes (si quieres que vean algo)
- Cualquier persona con el enlace

**Importante:** Los datos que cada persona registre se guardan **solo en su propio dispositivo**. No se comparten entre usuarios.

---

## 🎨 Personalizar

### Cambiar el Nombre:

Busca en `index.html` la línea:

```html
<h1>🏡 InmoCloud</h1>
```

Y cambia "InmoCloud" por el nombre que quieras.

### Cambiar los Colores:

Busca en `index.html` la sección `:root {` y modifica:

```css
:root {
    --primary: #1a4d2e;      /* Verde principal */
    --accent: #d4af37;        /* Dorado */
    --bg: #faf8f3;           /* Fondo */
}
```

---

## 🔐 Hacer el Repositorio Privado

Si NO quieres que otros vean el código:

1. Ve a Settings → General (en tu repositorio)
2. Baja hasta "Danger Zone"
3. Haz clic en "Change repository visibility"
4. Selecciona "Make private"

**Nota:** GitHub Pages gratuito solo funciona con repositorios públicos. Para privados necesitas GitHub Pro.

---

## 🆘 Problemas Comunes

### "404 - File not found"

- Verifica que el archivo se llame exactamente `index.html` (no Index.html ni index.HTML)
- Espera 2-3 minutos después de activar GitHub Pages
- Verifica que GitHub Pages esté activado (Settings → Pages)

### "La app no se ve bien"

- Limpia la caché del navegador (Ctrl+Shift+R o Cmd+Shift+R)
- Prueba en modo incógnito
- Verifica que todo el código de `index.html` se haya copiado correctamente

### "Los cambios no se reflejan"

- GitHub Pages tarda 1-2 minutos en actualizarse
- Limpia la caché del navegador
- Verifica que los cambios se hayan guardado en GitHub

### "No puedo activar GitHub Pages"

- Asegúrate de tener al menos un archivo en el repositorio
- Verifica que el repositorio sea público
- Prueba seleccionar la rama "main" en Source

---

## 📚 Recursos Adicionales

- [Documentación oficial de GitHub Pages](https://docs.github.com/en/pages)
- [Guía de Git](https://git-scm.com/doc)
- [Tutorial de GitHub](https://guides.github.com/activities/hello-world/)

---

## ✨ ¡Listo!

Ahora tienes tu propia app inmobiliaria en la nube, accesible desde cualquier lugar con un simple enlace.

**Tu URL será:**
```
https://TU-USUARIO.github.io/inmocloud/
```

¡Guárdala en favoritos y empieza a gestionar tus clientes! 🏡

---

**¿Necesitas ayuda?** Abre un issue en este repositorio o consulta el README.md completo.
