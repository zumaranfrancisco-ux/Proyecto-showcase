# Proyecto-showcase 🚀

**El Proyecto-showcase** es una plataforma de catálogo dinámico desarrollada con **Vue.js**. El proyecto implementa una arquitectura moderna orientada a componentes, gestión de estado centralizada y un enfoque robusto en la calidad de código mediante pruebas automatizadas.

![Texto descriptivo](./assets/img/vista-general.png)
![Texto descriptivo](./assets/img/vista-general2.png)

## ✨ Características Principales

- **Interfaz Dinámica:** Catálogo de productos alimentado en tiempo real mediante el consumo de APIs externas con **Axios**.
- **Gestión de Estado Pro:** Arquitectura de datos escalable utilizando **Vuex**, organizada por módulos (productos, filtros y favoritos).
- **Experiencia de Usuario (UX):** Control detallado de estados de carga, gestión de errores y filtrado avanzado por categorías.
- **Diseño Profesional:** Interfaz responsive adaptada a cualquier dispositivo, con soporte nativo para **Modo Oscuro/Claro**.
- **Calidad Garantizada:** Suite de pruebas integradas que cubren desde la unidad del componente hasta el flujo completo del usuario (E2E).

---

## 🛠️ Stack Tecnológico

- **Core:** Vue.js + Vue CLI
- **Estado Global:** Vuex (Módulos, Getters, Actions)
- **Comunicación:** Axios
- **UI/UX:** [Nombre de la librería, ej: Vuetify/Element Plus]
- **Testing:** Jest & Cypress

---

## 🚀 Instalación y Uso

1.  **Clonar el repositorio:**

    ```bash
    git clone https://github.com
    cd proyecto-showcase
    ```

2.  **Instalar dependencias:**

    ```bash
    npm install
    ```

3.  **Servidor de desarrollo:**
    ```bash
    npm run serve
    ```

---

## 🧪 Pruebas Automatizadas

![Texto descriptivo](./assets/img/test.png)

Para asegurar la estabilidad del proyecto, contamos con dos capas de testing:

- **Pruebas Unitarias (Jest):** Verificación del renderizado de componentes críticos y lógica de errores.
- **Pruebas End-to-End (Cypress):** Validación de flujos de usuario, como la búsqueda y filtrado de productos.

```bash
# Ejecutar tests unitarios
npm run test:unit

# Ejecutar tests E2E
npm run test:e2e
```
