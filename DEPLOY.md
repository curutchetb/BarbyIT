# ☁️ Deploy en Vercel — Guía paso a paso

Guía completa para publicar **BarbyIT** en Vercel, gratis y en minutos.

---

## Opción A — Deploy desde GitHub (recomendado ✅)

Es la forma más fácil: conectás tu repo una sola vez y cada `git push` hace deploy automático.

### 1. Subir el proyecto a GitHub

Si todavía no tenés el repo en GitHub:

```bash
# Dentro de la carpeta del proyecto
git init
git add .
git commit -m "🎀 Initial commit — BarbyIT landing"
git branch -M main
git remote add origin https://github.com/curutchetb/BarbyIT.git
git push -u origin main
```

Si ya tenés el repo, simplemente hacé push de los cambios:

```bash
git add .
git commit -m "✨ Update landing page"
git push
```

---

### 2. Crear cuenta en Vercel

1. Ir a **[vercel.com](https://vercel.com)**
2. Hacer clic en **"Sign Up"**
3. Elegir **"Continue with GitHub"** (así se conectan automáticamente)
4. Autorizar el acceso

---

### 3. Importar el repositorio

1. En el dashboard de Vercel, hacer clic en **"Add New… → Project"**
2. Buscar y seleccionar **`BarbyIT`**
3. Hacer clic en **"Import"**

---

### 4. Configurar el proyecto

Vercel detecta Astro automáticamente. Verificar que quede así:

| Campo | Valor |
|---|---|
| Framework Preset | **Astro** |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

> ⚠️ Si no detecta Astro automáticamente, seleccionarlo en **Framework Preset**.

---

### 5. Deploy 🚀

Hacer clic en **"Deploy"** y esperar ~2 minutos.

Vercel te va a dar una URL del tipo:
```
https://barbyit-xxxx.vercel.app
```

¡Tu sitio ya está online! 🎉

---

### 6. (Opcional) Personalizar el dominio del proyecto

Para tener una URL más limpia como `barbyit.vercel.app`:

1. Ir a **Settings → Domains** en tu proyecto de Vercel
2. Escribir el nombre deseado, por ejemplo: `barbyit`
3. Guardar → la URL queda como `barbyit.vercel.app` (gratis)

---

### 7. Deploy automático en cada push

A partir de ahora, cada vez que hagas:

```bash
git add .
git commit -m "descripción del cambio"
git push
```

Vercel va a detectar el cambio y redesplegar automáticamente en ~1 minuto. 🔄

---

## Opción B — Deploy desde la CLI de Vercel

Si preferís hacerlo todo desde la terminal:

```bash
# Instalar Vercel CLI globalmente
npm install -g vercel

# Ir a la carpeta del proyecto
cd BarbyIT

# Hacer login (abre el browser)
vercel login

# Deploy (sigue las instrucciones interactivas)
vercel

# Para deploy a producción
vercel --prod
```

---

## Variables de entorno (si necesitás en el futuro)

Si en algún momento agregás un form de contacto con un servicio externo (EmailJS, Resend, etc.):

1. Vercel Dashboard → tu proyecto → **Settings → Environment Variables**
2. Agregar clave y valor
3. Redeploy para que tome efecto

```bash
# O desde la CLI
vercel env add NOMBRE_VARIABLE
```

---

## Cheatsheet de comandos Git + Deploy

```bash
# Ver estado del repo
git status

# Agregar todos los cambios
git add .

# Commit con mensaje
git commit -m "🎀 descripción del cambio"

# Push → dispara deploy automático en Vercel
git push

# Ver logs del último deploy
vercel logs

# Ver URL de producción
vercel --prod
```

---

## Troubleshooting común

| Problema | Solución |
|---|---|
| Build falla con error de Astro | Verificar que `astro.config.mjs` tenga `output: 'static'` |
| CSS no carga | Chequear que Tailwind esté configurado en `astro.config.mjs` |
| La URL no actualiza | Hacer un nuevo push o ir a Vercel → Deployments → Redeploy |
| Error 404 en rutas | Agregar `trailingSlash: 'always'` en `astro.config.mjs` |

---

## astro.config.mjs de referencia

```js
import { defineConfig } from 'astro/config';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  integrations: [tailwind()],
  output: 'static',   // ← importante para Vercel
});
```

---

<p align="center">
  Cualquier duda → <a href="mailto:Curutchetb@gmail.com">Curutchetb@gmail.com</a> 💌
</p>
