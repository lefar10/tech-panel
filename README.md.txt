# 🚀 Panel de Tecnologías Emergentes

Aplicación web interactiva desarrollada con React que permite visualizar, agregar y marcar tecnologías emergentes como favoritas.

## 📋 Tabla de Contenidos

- [Características](#características)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Instalación](#instalación)
- [Uso](#uso)
- [Pruebas Unitarias](#pruebas-unitarias)
- [Uso de GitHub Copilot](#uso-de-github-copilot)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Aprendizajes](#aprendizajes)

## ✨ Características

- ✅ Lista inicial de 5 tecnologías emergentes precargadas
- ✅ Formulario para agregar nuevas tecnologías (nombre y descripción)
- ✅ Sistema de favoritos con cambio visual
- ✅ Eliminación de tecnologías
- ✅ Contador en tiempo real de tecnologías totales y favoritas
- ✅ Interfaz responsive y moderna
- ✅ Validación de formularios (no permite campos vacíos)
- ✅ Atajo de teclado (Enter) para agregar tecnologías
- ✅ **10 pruebas unitarias automatizadas con Jest y React Testing Library**

## 🛠️ Tecnologías Utilizadas

- **React 18.x** - Biblioteca principal de UI
- **Jest** - Framework de pruebas unitarias
- **React Testing Library** - Utilidades para probar componentes React
- **CSS3** - Estilos personalizados
- **GitHub Copilot** - Asistente de IA para desarrollo

## 📦 Instalación

### Prerrequisitos

- Node.js (v14 o superior)
- npm o yarn

### Pasos de instalación
```bash
# Clonar el repositorio
git clone https://github.com/lefar10/tech-panel.git

# Entrar al directorio
cd tech-panel

# Instalar dependencias
npm install

# Ejecutar la aplicación
npm start
```

La aplicación estará disponible en `http://localhost:3000`

## 🎮 Uso

### Agregar una Tecnología

1. Escribe el nombre de la tecnología en el campo "Nombre de la tecnología"
2. (Opcional) Agrega una descripción
3. Haz clic en "Agregar Tecnología" o presiona Enter

### Marcar como Favorita

- Haz clic en el botón de estrella (☆) junto a la tecnología
- La tecnología se resaltará con fondo amarillo y mostrará ⭐

### Eliminar una Tecnología

- Haz clic en el botón de eliminar (🗑️) junto a la tecnología

## 🧪 Pruebas Unitarias

### Ejecutar las pruebas
```bash
# Ejecutar todas las pruebas
npm test

# Ejecutar pruebas con cobertura
npm test -- --coverage

# Ejecutar pruebas en modo watch
npm test -- --watch
```

### Pruebas Implementadas

| # | Descripción | Estado |
|---|-------------|--------|
| 1 | Carga de al menos 4 tecnologías al iniciar | ✅ |
| 2 | Mostrar nombre de cada tecnología | ✅ |
| 3 | Agregar nueva tecnología mediante formulario | ✅ |
| 4 | Agregar tecnología sin recargar página | ✅ |
| 5 | Marcar tecnología como favorita (cambio visual) | ✅ |
| 6 | Desmarcar tecnología como favorita | ✅ |
| 7 | Validación: no agregar con nombre vacío | ✅ |
| 8 | Eliminar tecnología de la lista | ✅ |
| 9 | Agregar tecnología con tecla Enter | ✅ |
| 10 | Marcar múltiples tecnologías como favoritas | ✅ |

### Cobertura de Código
```
Statements   : 100%
Branches     : 100%
Functions    : 100%
Lines        : 100%
```

## 🤖 Uso de GitHub Copilot

### Código Sugerido por la IA

#### 1. Estructura de Pruebas (70% sugerido por IA)
```javascript
// GitHub Copilot sugirió esta estructura básica:
test('debe cargar al menos 4 tecnologías emergentes al iniciar', () => {
  render(<TechPanel />);
  const techItems = screen.getAllByTestId(/tech-item-/);
  expect(techItems.length).toBeGreaterThanOrEqual(4);
});
```

**Ajuste manual realizado:**
- Cambié `getAllByTestId(/tech-item-/)` por búsqueda en el contenedor padre
- Agregué comentarios explicativos
- Mejoré la semántica de los testid

#### 2. Eventos de Usuario (80% sugerido por IA)
```javascript
// Copilot generó esta lógica de simulación de eventos:
fireEvent.change(nameInput, { target: { value: 'Nueva Tech' } });
fireEvent.click(addButton);
```

**Ajuste manual realizado:**
- Agregué validaciones adicionales post-acción
- Incluí verificaciones del estado del DOM
- Mejoré los mensajes de aserción

#### 3. Validación de Favoritos (90% sugerido por IA)
```javascript
// Copilot sugirió casi completamente esta prueba:
fireEvent.click(favoriteButton);
expect(techItem).toHaveClass('favorite');
expect(favoriteCount.textContent).toContain('1');
```

**Ajuste manual realizado:**
- Agregué verificación del estado inicial
- Incluí prueba de toggle (marcar/desmarcar)

#### 4. Prueba de Enter Key (100% generado por IA)

Esta prueba fue generada **completamente** por GitHub Copilot:
```javascript
test('debe agregar tecnología al presionar Enter en el input', () => {
  render(<TechPanel />);
  const nameInput = screen.getByTestId('tech-name-input');
  
  fireEvent.change(nameInput, { target: { value: '5G y 6G Networks' } });
  fireEvent.keyPress(nameInput, { key: 'Enter', code: 'Enter', charCode: 13 });
  
  expect(screen.getByText('5G y 6G Networks')).toBeInTheDocument();
});
```

**Sin ajustes:** Funcionó perfectamente a la primera.

### Código Corregido o Ajustado Manualmente

#### 1. Testids vs QuerySelectors

**Sugerencia de Copilot:**
```javascript
const techItems = document.querySelectorAll('.tech-item');
```

**Ajuste manual:**
```javascript
const techItems = screen.getByTestId('tech-list').children;
```

**Razón:** Usar `data-testid` es una mejor práctica que depender de clases CSS.

#### 2. Validación de Campos Vacíos

**Sugerencia de Copilot:**
```javascript
fireEvent.change(nameInput, { target: { value: '' } });
```

**Ajuste manual:**
```javascript
fireEvent.change(nameInput, { target: { value: '   ' } });
```

**Razón:** Probar con espacios en blanco es más robusto (caso edge).

#### 3. Contador de Favoritos

**Sugerencia de Copilot:**
```javascript
expect(favoriteCount).toHaveTextContent('Favoritas: 1');
```

**Ajuste manual:**
```javascript
const favoriteCount = screen.getByTestId('favorite-count');
expect(favoriteCount.textContent).toContain('1');
```

**Razón:** Más flexible ante cambios en el texto exacto del badge.

### Estadísticas de Uso de IA

| Aspecto | % Generado por IA | % Ajustado Manualmente |
|---------|-------------------|------------------------|
| Estructura de tests | 70% | 30% |
| Lógica de eventos | 80% | 20% |
| Aserciones | 60% | 40% |
| Comentarios | 20% | 80% |
| Casos edge | 30% | 70% |
| **TOTAL** | **52%** | **48%** |

## 📂 Estructura del Proyecto
```
tech-panel/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── TechPanel.jsx          # Componente principal
│   │   └── TechPanel.test.jsx     # Pruebas unitarias
│   ├── styles/
│   │   └── TechPanel.css          # Estilos
│   ├── App.js                     # Componente raíz
│   ├── index.js                   # Punto de entrada
│   └── setupTests.js              # Configuración de Jest
├── package.json
├── README.md
└── .gitignore
```

## 🎓 Aprendizajes

### Sobre React

1. **Gestión de Estado con useState**
   - Aprendí a manejar estados complejos (arrays de objetos)
   - Actualización inmutable del estado con spread operator
   - Sincronización de múltiples estados relacionados

2. **Componentes y Props**
   - Importancia de componentes auto-contenidos
   - Uso de `data-testid` para facilitar pruebas
   - Semántica HTML apropiada (article, section, header)

3. **Eventos y Formularios**
   - Manejo de eventos sintéticos de React
   - Validación de formularios antes de actualizar el estado
   - Shortcuts de teclado (Enter para submit)

### Sobre Pruebas Automatizadas

1. **React Testing Library**
   - Filosofía de "probar como un usuario lo usaría"
   - Diferencia entre `getBy`, `queryBy` y `findBy`
   - Uso de `fireEvent` vs `userEvent` para simulaciones

2. **Jest**
   - Estructura de `describe` y `test`
   - Uso de matchers (`toBeInTheDocument`, `toHaveClass`, etc.)
   - Importancia de probar casos felices Y casos edge

3. **Cobertura de Código**
   - Cómo alcanzar 100% de cobertura de manera significativa
   - No solo cubrir líneas, sino flujos de usuario reales
   - Balance entre cantidad y calidad de pruebas

### Sobre GitHub Copilot y Asistentes de IA

#### Fortalezas de la IA

1. **Generación de Código Boilerplate**
   - Copilot es excelente generando estructuras repetitivas
   - Acelera significativamente pruebas similares
   - Sugiere imports y configuraciones correctas

2. **Patrones Conocidos**
   - Reconoce patrones de testing de React
   - Sugiere nombres de variables consistentes
   - Propone estructuras de prueba estándar

3. **Autocompletado Inteligente**
   - Completa líneas basándose en contexto
   - Sugiere aserciones apropiadas
   - Genera casos de prueba relacionados

#### Limitaciones de la IA

1. **Casos Edge**
   - No siempre considera casos límite
   - Puede omitir validaciones importantes
   - Requiere supervisión para pruebas robustas

2. **Contexto del Negocio**
   - No entiende requisitos específicos del proyecto
   - Puede generar pruebas irrelevantes
   - Necesita guía para casos de uso complejos

3. **Mejores Prácticas**
   - A veces sugiere antipatrones (ej: querySelector)
   - Puede no seguir convenciones del equipo
   - Requiere revisión para mantener calidad

#### Mejores Prácticas para Usar IA en Desarrollo

1. **Usar IA como Asistente, No como Reemplazo**
   - Revisar siempre el código generado
   - Entender qué hace cada línea
   - Ajustar según mejores prácticas del proyecto

2. **Comentarios como Guía**
   - Escribir comentarios descriptivos ayuda a Copilot
   - Especificar el comportamiento esperado
   - Usar ejemplos para guiar la generación

3. **Iteración y Refinamiento**
   - Primera sugerencia raramente es la definitiva
   - Iterar sobre el código generado
   - Combinar múltiples sugerencias

4. **Aprendizaje Continuo**
   - Usar IA para aprender nuevos patrones
   - Comparar soluciones propias vs sugeridas por IA
   - Investigar por qué la IA sugiere ciertas soluciones

### Conclusiones Finales

1. **Balance IA-Humano es Clave**
   - Aproximadamente 50% del código de pruebas fue sugerido por IA
   - El otro 50% requirió ajustes, validaciones y casos edge
   - La mejor práctica es combinar velocidad de IA con criterio humano

2. **Pruebas Automatizadas son Esenciales**
   - Dan confianza para refactorizar
   - Documentan el comportamiento esperado
   - Previenen regresiones en el futuro

3. **React + Testing Library = Excelente Combinación**
   - Testing Library fuerza a pensar como usuario
   - Jest provee herramientas potentes y flexibles
   - React hace fácil escribir componentes testables

## 🔗 Enlaces Útiles

- [Enlace a CodePen](https://codepen.io/RAFAEL-PROA-O-RODRIGUEZ/pen/bNeGorm)
- [Repositorio en GitHub](https://github.com/lefar10/tech-panel)
- [React Testing Library Docs](https://testing-library.com/react)
- [Jest Documentation](https://jestjs.io/)

## 👤 Autor

**Rafael Proaño**
- GitHub: [@tu-usuario](https://github.com/lefar10)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

⭐ **Si este proyecto te fue útil, considera darle una estrella en GitHub**