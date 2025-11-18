# Instrucciones para Configurar GitHub Pages

## ✅ Archivos Verificados

Los siguientes archivos están en el repositorio:
- ✓ `index.html` - Dashboard principal
- ✓ `datos_dashboard.json` - Datos del dashboard
- ✓ Scripts Python (explore_data.py, process_eeg.py, visualize_signals.py, classify.py, main.py)
- ✓ README.md
- ✓ requirements.txt

## 🔧 Configurar GitHub Pages

### Paso 1: Ir a Settings
1. Ve a tu repositorio: https://github.com/felirangelp/Se-ales-EEG-para-Detecci-n-de-Convulsiones
2. Haz clic en **Settings** (Configuración) en el menú superior del repositorio

### Paso 2: Configurar Pages
1. En el menú lateral izquierdo, busca y haz clic en **Pages**
2. En la sección **Source** (Fuente):
   - **Branch**: Selecciona `main`
   - **Folder**: Selecciona `/ (root)`
3. Haz clic en **Save** (Guardar)

### Paso 3: Esperar el Despliegue
- GitHub Pages tarda 1-2 minutos en desplegar
- Verás un mensaje verde indicando que el sitio está publicado
- La URL será: `https://felirangelp.github.io/Se-ales-EEG-para-Detecci-n-de-Convulsiones/`

## 🌐 Acceder al Dashboard

Una vez configurado, el dashboard estará disponible en:

**https://felirangelp.github.io/Se-ales-EEG-para-Detecci-n-de-Convulsiones/**

O directamente en:

**https://felirangelp.github.io/Se-ales-EEG-para-Detecci-n-de-Convulsiones/index.html**

## ⚠️ Solución de Problemas

### Si el dashboard no carga:
1. Verifica que GitHub Pages esté activado (Settings → Pages)
2. Espera 2-3 minutos después de activar Pages
3. Verifica que `index.html` esté en la raíz del repositorio
4. Verifica que `datos_dashboard.json` esté en la misma carpeta que `index.html`
5. Abre la consola del navegador (F12) para ver errores

### Si ves un error 404:
- Asegúrate de que la rama sea `main` (no `master`)
- Verifica que el archivo se llame exactamente `index.html` (minúsculas)

## 📝 Notas

- El dashboard usa Plotly.js desde CDN, no requiere archivos locales adicionales
- Los datos están en `datos_dashboard.json` en la misma carpeta
- Todos los scripts Python están disponibles para ver cómo se construyó

