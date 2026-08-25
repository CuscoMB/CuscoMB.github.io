# Tu Portfolio Profesional - Data Analytics

## 🚀 Cómo crear tu sitio en GitHub Pages

### Paso 1: Crear un repositorio en GitHub

1. Ve a [github.com](https://github.com) y crea una cuenta si no la tienes
2. Haz clic en "+" → "New repository"
3. **Nombre importante:** `tu-usuario.github.io`
   - Reemplaza `tu-usuario` con tu nombre de usuario de GitHub
   - Por ejemplo: `cusco-moreyra.github.io`
4. Selecciona "Public"
5. Haz clic en "Create repository"

### Paso 2: Subir el archivo HTML

**Opción A: Usando GitHub Web (más fácil)**

1. Abre tu nuevo repositorio
2. Haz clic en "Add file" → "Upload files"
3. Arrastra y suelta el archivo `index.html` que descargaste
4. Haz clic en "Commit changes"
5. **¡Listo!** Tu sitio estará en: `https://tu-usuario.github.io`

**Opción B: Usando Git (línea de comandos)**

```bash
# Clona tu repositorio
git clone https://github.com/tu-usuario/tu-usuario.github.io
cd tu-usuario.github.io

# Copia el archivo index.html aquí
cp index.html .

# Sube los cambios
git add index.html
git commit -m "Initial portfolio"
git push origin main
```

### Paso 3: Esperar (máximo 5 minutos)

GitHub Pages necesita unos minutos para desplegar. Luego verifica en:
`https://tu-usuario.github.io`

---

## 🎨 Cómo personalizar tu sitio

### 1. Cambiar colores

Abre `index.html` en un editor de texto y busca `:root`:

```css
:root {
    --bg-primary: #FAFAF8;      /* Color de fondo principal */
    --bg-secondary: #F3EDE4;    /* Color de fondo secundario */
    --text-primary: #1a1a1a;    /* Color de texto principal */
    --text-secondary: #666;      /* Color de texto secundario */
    --accent: #2D5A3D;           /* Color de acentos (verde) */
    --border: #E8E2D8;           /* Color de bordes */
}
```

Puedes cambiar los códigos hex a los colores que prefieras.

### 2. Actualizar información

Busca estas secciones y cambia según corresponda:

**Tu nombre y contacto:**
```html
<h1><a href="#top">Cusco Moreyra</a></h1>
```

**Tus links de contacto:**
```html
<a href="https://linkedin.com/in/cusco-moreyra" target="_blank">LinkedIn</a>
<a href="mailto:cusco.moreyra.berrios@gmail.com">Email</a>
<a href="tel:+51959286703">+51 959 286 703</a>
```

**Sección About (Perfil):**
Cambia el contenido en la sección `id="about"` con tu información.

**Case Studies:**
Reemplaza los casos ficticios con tus proyectos reales en la sección `id="cases"`.

**Experiencia:**
Actualiza tu trayectoria en la sección `id="trajectory"`.

### 3. Idiomas

El sitio es **bilingüe ES/EN** automáticamente. Los textos están dentro de etiquetas:

```html
<span class="es">Texto en español</span>
<span class="en">Text in English</span>
```

Para cambiar solo uno, busca y modifica el span correspondiente.

---

## 📱 Responsive Design

El sitio está optimizado para:
- 💻 Desktop (1000px+)
- 📱 Tablet (768px)
- 📱 Mobile (320px+)

---

## 🔧 Estructura del archivo

```html
- Estilos CSS (líneas 1-300)
  - Variables de color
  - Tipografía
  - Layout responsive

- HTML (líneas 301+)
  - Header con navegación
  - 6 Secciones principales:
    1. About (Perfil)
    2. Expertise (Especialidades)
    3. Cases (Casos de estudio)
    4. Experience (Trayectoria)
    5. Projects (Proyectos)
    6. Contact (Contacto)

- JavaScript (final)
  - Toggle de idiomas
  - Guardado de preferencia de idioma
```

---

## 🎯 Próximos pasos

### Mejorar el sitio:
1. **Agregar foto de perfil:** Busca una sección con `<img>` y actualiza el src
2. **Añadir más proyectos:** Duplica un case-card en la sección de Projects
3. **Conectar Google Analytics:** Agrega tu ID de GA4 al head
4. **Dominio personalizado:** Compra un dominio y conectalo a GitHub Pages

### Mantener actualizado:
- Actualiza tu experiencia cada que tengas un cambio
- Agrega nuevos casos de estudio
- Mantén los links activos (LinkedIn, Email)
- Revisa mobile cada que hagas cambios

---

## 🐛 Solución de problemas

**P: Mi sitio no se ve después de subir**
R: Espera 5 minutos. GitHub Pages tarda en desplegar. Luego limpia el caché del navegador (Ctrl+Shift+Delete)

**P: ¿Cómo cambio el nombre del repositorio?**
R: En GitHub, ve a Settings → Rename repository. Debe ser `usuario.github.io`

**P: ¿Puedo usar un dominio personalizado?**
R: Sí. Ve a Settings → Pages → Custom domain y sigue las instrucciones de tu proveedor de dominio.

**P: ¿Cómo edito después de subir?**
R: Opción A: Edita en GitHub directamente (click en el archivo)
Opción B: Clona, edita localmente, haz push nuevamente

---

## 📚 Recursos útiles

- [Documentación oficial GitHub Pages](https://pages.github.com/)
- [Colores web (hex codes)](https://htmlcolorcodes.com/)
- [Font pairings](https://www.fontpair.co/)
- [Optimizar imágenes](https://tinypng.com/)

---

## 🎓 Inspiración

Tu portfolio se inspiró en: https://maskai-ia.github.io/

Elementos adaptados:
- ✅ Diseño minimalista
- ✅ Navegación por secciones
- ✅ Estadísticas visuales
- ✅ Case studies
- ✅ Bilingual (ES/EN)
- ✅ Responsive design
- ✅ Sem dependencias externas

---

**¿Preguntas?** Contáctame o revisa el código HTML - está completamente comentado y fácil de modificar.

¡Tu portfolio está listo para mostrar al mundo! 🚀
