# La Calculadora del Químico

Aplicación web estática (extraída y mejorada desde su versión Android) con herramientas de cálculo analítico y farmacéutico, lista para desplegar en **Vercel**.

## Módulos incluidos

- **Calculadora Científica estilo Casio (`fx-Q991`)**:
  - Pantalla LCD dual (expresión arriba, resultado abajo) con indicador `SHIFT` y `Ans`.
  - Logaritmos (`log`, `ln`), exponenciales (`10ˣ`, `eˣ`, `×10ˣ`), potencias (`x²`, `x³`, `xʸ`, `x⁻¹`) y raíces (`√`, `³√`, `ʸ√x`).
  - Paréntesis con cierre automático, multiplicación implícita, constantes (`π`, `e`), soporte de teclado físico y botón para copiar resultados.
- **Regresión de Curvas** (gráficas con Chart.js)
- **Interpolación**
- **Estadística Básica**
- **Cromatografía**
- **Uniformidad USP <905>**
- **Soluciones**
- **Diluciones**
- **LOD / LOQ**

## Despliegue en Vercel

1. Sube este repositorio a GitHub.
2. En [Vercel](https://vercel.com), haz clic en **Add New Project** e importa el repositorio.
3. Framework Preset: **Other** (sitio estático, sin paso de compilación).
4. Haz clic en **Deploy**.
