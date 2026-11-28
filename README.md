# AreaFit Coach · FitLoop AI Identity

Web app de asistencia para entrenamiento en **AreaFit Quinta Sección (Mendoza)** y modo **Plan B Casa (2 × Kettlebells 10 kg)**, con estética oscura inspirada en **FitLoop AI**, registro serie por serie, Pirámide Invertida, bloques FST-7, visor biomecánico animado en SVG y efectos de sonido Web Audio API.

## Desplegar en Vercel desde GitHub

1. Creá un nuevo repositorio vacío en GitHub (por ejemplo `areafit-coach`).
2. Subí `index.html` (y este `README.md`) a la rama `main` del repositorio:
   ```bash
   git init
   git add .
   git commit -m "feat: AreaFit Coach web app"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/areafit-coach.git
   git push -u origin main
   ```
3. Entrá a **vercel.com** → **Add New...** → **Project**, importá el repositorio desde GitHub y hacé clic en **Deploy** (no requiere build command especial).
4. En el iPhone 13 (Safari), abrí la URL de Vercel y tocá **Compartir → Agregar a inicio** para usarla como app.
