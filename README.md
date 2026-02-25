# 🎨 RGB Dynamic Explorer



> Una herramienta interactiva y elegante para experimentar con el modelo de color RGB en tiempo real, permitiendo visualizar cambios instantáneos en la interfaz web.

[![Status](https://img.shields.io/badge/status-active-success.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tech Stack](https://img.shields.io/badge/tech-HTML5%20|%20CSS3%20|%20JS-blue.svg)](#)

---

## 📌 Tabla de Contenidos

1. [Descripción](#-descripción)
2. [Características](#-características)
3. [Stack Tecnológico](#-stack-tecnológico)
4. [Demo](#-demo)
5. [Instalación](#-instalación)
6. [Uso](#-uso)
7. [Roadmap 2026](#-roadmap-2026)
8. [Contribución](#-contribución)
9. [Licencia](#-licencia)

---

## 📖 Descripción

Este proyecto es una aplicación web que permite a los usuarios manipular los niveles de los canales de color: **Rojo**, **Verde** y **Azul**. Mediante controles deslizantes, el usuario puede generar millones de combinaciones cromáticas, viendo el resultado reflejado inmediatamente en el fondo de la pantalla y en indicadores numéricos precisos.

---

## ✨ Características

- **⚡ Control en Tiempo Real:** Los cambios se aplican al instante mediante el evento `change` en los inputs.
- **📏 Rango Preciso:** Ajuste fino de 0 a 255 para cada canal de color.
- **📱 Diseño Limpio:** Interfaz centrada con contenedores estilizados y bordes redondeados.
- **🎯 Indicadores Visuales:** Párrafos dinámicos que muestran el valor exacto de cada color primario.

---

## 🛠 Stack Tecnológico

- **HTML5:** Estructura de controles y etiquetas semánticas.
- **CSS3:** Estilos avanzados, Flexbox para alineación y diseño responsivo.
- **JavaScript (ES6+):** Lógica de actualización del DOM y gestión de eventos.

---

## 🎬 Demo

![Demo GIF](https://via.placeholder.com/600x400?text=Insertar+GIF+de+Funcionamiento+Aquí)

---

## ⚙️ Instalación

Para tener una copia funcional del proyecto en tu entorno local, sigue esta guía paso a paso:

1. **Clona el repositorio**
   Primero, descarga el código en tu computadora usando la terminal:

   ```bash
   git clone https://github.com/fredy80360/nombre-del-proyecto.git
   ```

2. **Accede al directorio del proyecto**
   Entra a la carpeta que se acaba de crear:

   ```bash
   cd nombre-del-proyecto
   ```

3. **Ejecución en el navegador**
   Dado que este proyecto utiliza tecnologías nativas del navegador, no necesitas instalar dependencias de Node.js ni configurar bases de datos. Tienes dos opciones:
   - **Opción A (Simple):** Busca el archivo `index.html` en tu explorador de archivos y haz doble clic sobre él para abrirlo en tu navegador.
   - **Opción B (Recomendada):** Si usas Visual Studio Code, haz clic derecho sobre `index.html` y selecciona "Open with Live Server". Esto permitirá que los cambios que hagas en el código se vean reflejados automáticamente.

💡 **Nota técnica para el usuario**

El proyecto ya viene con una configuración visual inicial:

- **Color de fondo base:** `rgb(23, 41, 56)`
- **Lógica de inicio:** Los sliders están pre-configurados para coincidir con el color de fondo inicial apenas carga el script.

---

## 🎮 Uso

1. **Carga la aplicación** en tu navegador usando uno de los métodos descritos en la sección de instalación.
2. **Ajusta los controles deslizantes (sliders)** para los canales RGB:
   - Arrastra el slider rojo para controlar el canal de **Rojo** (0-255)
   - Arrastra el slider verde para controlar el canal de **Verde** (0-255)
   - Arrastra el slider azul para controlar el canal de **Azul** (0-255)
3. **Observa los cambios en tiempo real:**
   - El fondo de la pantalla cambiará al color generado
   - Los números mostrados en pantalla reflejarán los valores exactos de cada canal
   - El código RGB se actualiza automáticamente

### Ejemplo de uso:

Para obtener un color rojo puro, establece:

- Rojo: 255
- Verde: 0
- Azul: 0

---

## 🗺️ Roadmap 2026

- [ ] **v1.1** - Convertidor de colores RGB a HEX
- [ ] **v1.2** - Análisis de paletas de colores
- [ ] **v1.3** - Exportar paletas en formato JSON
- [ ] **v1.4** - Modo oscuro para la interfaz
- [ ] **v2.0** - Selector de colores avanzado con gradientes
- [ ] **v2.1** - Historial de colores guardados localmente
- [ ] **v2.2** - Compatibilidad con modelos HSL y HSV

---

## 🤝 Contribución

Las contribuciones son bienvenidas. Para contribuir al proyecto:

1. Fork este repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

**Pautas de contribución:**

- Sigue el estilo de código existente
- Comenta tu código cuando sea necesario
- Prueba tus cambios antes de hacer push
- Actualiza el README si realizas cambios significativos

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Puedes ver los detalles en el archivo [LICENSE](LICENSE) para más información.

---

## 👨‍💻 Autor

Desarrollado con ❤️ por **JFrivas**

### Contacto

- GitHub:(https://github.com/fredy80360)
- Email: fredyrivas0714@gmail.com

---

**¡Gracias por usar RGB Dynamic Explorer! 🎨**
