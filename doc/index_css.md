# ÍNDICE COMENTADO DEL ARCHIVO CSS TETRIS

## 📁 ESTRUCTURA DEL ARCHIVO CSS

### 1. CONFIGURACIONES GLOBALES ⚙️

- Reset de márgenes y paddings
- Sistema de variables CSS (colores, fuentes, espaciados)
- Configuración base de box-sizing

### 2. ELEMENTOS BASE 🏗️

- Configuración de scroll suave (html)
- Estilos base del body (fondo, tipografía)
- Reset de enlaces y listas
- Control de scroll horizontal

### 3. ENCABEZADO / HEADER 🏷️

- Header fijo con sombra y bordes redondeados
- Contenedor del logo y animación hover
- Posicionamiento y z-index para superposición

### 4. NAVEGACIÓN PRINCIPAL 🧭

- Menú horizontal con flexbox
- Estilos de enlaces con transiciones
- Estados hover, active y aria-current
- Efectos visuales y sombras

### 5. CONTENIDO PRINCIPAL 📦

- Contenedor principal con altura mínima
- Cálculo para altura viewport menos header/footer

### 6. SECCIÓN PORTADA / HERO 🌟

- Fondo con gradiente y efecto overlay
- Animación de título Tetris flotante
- Subtítulo responsive con sombras
- Imagen de fondo fija (parallax)

### 7. CARRUSEL AUTOMÁTICO 🎠

- Carrusel 100% CSS sin JavaScript
- Animación automática con keyframes
- Pausa al hacer hover
- Botones de navegación (flechas)
- Indicadores de posición
- Sistema de grid para contenido
- Variantes de botones con gradientes

### 8. BANNERS DECORATIVOS 🎨

- Imágenes de separación con animación
- Variantes específicas (separador-1, separador-2, etc.)
- Efectos parallax y bordes decorativos
- Gradientes superpuestos

### 9. SECCIONES DE CONTENIDO GENERAL 📄

- Contenedores base para secciones
- Divisores animados con brillo
- Títulos de sección con línea decorativa
- Sistema de contenedores responsivos

### 10. ESTILOS ESPECÍFICOS POR SECCIÓN 🎯

- Historia: Tema Cyan (I-piece) - Animación de brillo
- Autor: Tema Azul (J-piece) - Animación de rotación
- Gameplay: Tema Naranja (L-piece) - Animación de movimiento
- Tienda: Tema Amarillo (O-piece) - Animación de brillo
- Contacto: Tema Verde (S-piece) - Animación fluida
- Galería: Tema Púrpura (T-piece) - Animación de pulso
- Productos: Tema Rojo (Z-piece) - Animación de energía

** Cada sección incluye:**

- Gradientes personalizados
- Patrones de fondo Tetris
- Bordes temáticos
- Sombras y efectos
- Animaciones específicas
- Efectos de texto neón

### 11. PIE DE PÁGINA / FOOTER 👣

- Gradiente de fondo con borde superior
- Logo y eslogan
- Navegación de pie con efectos hover
- Redes sociales con iconos y colores específicos
- Sección legal y copyright
- Mensaje educativo
- Créditos de desarrollo
- Botón "volver arriba" animado
- Efecto de brillo animado en borde

### 12. RESPONSIVE DESIGN 📱

- Tablets (768px - 991px):
  - Ajustes de padding y espaciado
  - Reducción de elementos visuales
  - Móviles (< 768px):
  - Carrusel compacto
  - Navegación en columna
  - Redes sociales más pequeñas
  - Reducción de efectos para performance
  - Footer optimizado

### 13. ACCESIBILIDAD ♿

- Enfoque visible para navegación por teclado
- Soporte para alto contraste
- Preferencias de movimiento reducido
- Modo oscuro del sistema
- Ajustes para mejor rendimiento

### 14. UTILIDADES 🛠️

- Clases helper (texto-centrado, oculto, sombra)
- Estados de carga
- Highlight para scroll suave

## 🔑 CARACTERÍSTICAS PRINCIPALES

### Sistema de Diseño:

- ✅ Variables CSS para consistencia
- ✅ Espaciados escalables (xs, sm, md, lg, xl)
- ✅ Paleta de colores Tetris completa

### Efectos Visuales:

- ✅ Animaciones CSS personalizadas
- ✅ Gradientes complejos
- ✅ Sombras y brillos
- ✅ Efectos hover en todos los elementos interactivos

### Responsive:

- ✅ Mobile-first approach
- ✅ Breakpoints claros (767px, 991px)
- ✅ Optimización para performance móvil

### Accesibilidad:

- ✅ Soporte para preferencias del sistema
- ✅ Navegación por teclado
- ✅ Controles de movimiento reducido

### Organización del Código:

- ✅ Comentarios detallados en cada sección
- ✅ Estructura lógica y jerárquica
- ✅ Separación clara de responsabilidades

## 🎨 PALETA DE COLORES TETRIS

| Color    | Variable         | Uso Principal               |
|----------|------------------|-----------------------------|
| Rojo     | --color-rojo     | Sección Productos (Z-piece) |
| Naranja  | --color-naranja  | Sección Gameplay (L-piece)  |
| Amarillo | --color-amarillo | Sección Tienda (O-piece)    |
| Verde    | --color-verde    | Sección Contacto (S-piece)  |
| Cyan     | --color-cyan     | Sección Historia (I-piece)  |
| Azul     | --color-azul     | Sección Autor (J-piece)     |
| Púrpura  | --color-purpura  | Sección Galería (T-piece)   |

## 📏 ESPACIADO CONSISTENTE

| Variable       | Valor | Uso                 |
|----------------|-------|---------------------|
| --espaciado-xs | 10px  | Elementos pequeños  |
| --espaciado-sm | 20px  | Padding interno     |
| --espaciado-md | 30px  | Márgenes medios     |
| --espaciado-lg | 40px  | Separación de secciones |
| --espaciado-xl | 80px  | Espaciado grande    |

## 🚀 PERFORMANCE OPTIMIZATIONS

### Animaciones optimizadas:

- will-change en elementos animados
- Reducción en dispositivos móviles
- Soporte para prefers-reduced-motion

### Responsive eficiente:###

- Media queries específicas
- Carga condicional de efectos
- Imágenes optimizadas

### Código mantenible:###

- Variables reutilizables
- Comentarios descriptivos
- Estructura modular

## 🔍 BUSQUEDA RÁPIDA POR SECCIÓN

Para encontrar rápidamente estilos específicos:

- Variables: Buscar `:root`
- Header: Buscar `.encabezado`
- Navegación: Buscar `.navegacion`
- Carrusel: Buscar `.carousel-`
- Sección específica: Buscar `#seccion-`
- Footer: Buscar `.footer-`
- Responsive: Buscar `@media`
- Animaciones: Buscar `@keyframes`
