[readme_del_repositorio_hub_apps.md](https://github.com/user-attachments/files/36269877/readme_del_repositorio_hub_apps.md)
<div align="center">

# 🧊 Hub Apps

**Lanzador web autocontenido y personalizable para centralizar, organizar y sincronizar tus aplicaciones web directamente sobre `apps.json` en GitHub Pages.**

[![Abrir App en GitHub Pages](https://img.shields.io/badge/Abrir_App_en_Vivo-GitHub_Pages-ff7b00?style=for-the-badge&logo=githubpages&logoColor=white)](https://fotovideorostik.github.io/hub-apps/)
[![Base de Datos](https://img.shields.io/badge/Persistencia-apps.json-151311?style=for-the-badge&logo=json&logoColor=ff7b00)](#-estructura-del-repositorio)
[![Personalización](https://img.shields.io/badge/10_Colores_de_Acento-Montserrat_Bold-292522?style=for-the-badge&logo=css3&logoColor=ff7b00)](#-personalización-y-gestión-de-accesos)

</div>

---

## 🌐 Acceso directo

- **Aplicación desplegada:** <https://fotovideorostik.github.io/hub-apps/>
- **Archivo de persistencia:** `apps.json` (rama `main`)

---

## ✨ Características principales

| Módulo | Descripción |
| :--- | :--- |
| **🔄 Persistencia en GitHub** | Lectura y escritura directa contra la API de contenidos de GitHub mediante un *Personal Access Token (PAT)*, sincronizando aplicaciones y ajustes visuales en `apps.json` sin editar el código HTML. |
| **📱 Gestión completa de WebApps** | Añade, edita o elimina accesos directos (nombre, URL y emoji) desde cualquier dispositivo móvil o escritorio, con botones flotantes animados en el **Modo Edición**. |
| **🎨 Personalización Studio** | Editor integrado para modificar los títulos y subtítulos de cabecera y sección, además de elegir entre **10 colores de acento** que actualizan dinámicamente la interfaz y el icono wireframe 3D de la pestaña. |
| **✒️ Estética Dark/Light y Montserrat** | Interfaz diseñada bajo la estética *Studio* con soporte para modo oscuro (`#0c0b0a`) y claro (`#f7f5f2`), utilizando tipografía **Montserrat** y títulos destacados en **Montserrat Bold**. |
| **⚡ Buscador y Modo Lectura Público** | Filtrado instantáneo por nombre o URL y lectura automática de `apps.json` en dispositivos sin token configurado, con respaldo local en `localStorage`. |

---

## 🎨 Personalización y gestión de accesos

- **🗂️ Cuadrícula Adaptativa:** Distribución optimizada de **3 columnas en móvil**, **4 en tablet** y **5 en escritorio**, con botón flotante (`+`) en pantallas táctiles para agregar herramientas al instante.
- **✏️ Modo Edición (`Editar`):** Activa una animación visual sobre las tarjetas y despliega controles rápidos en cada acceso para modificar su nombre, enlace o emoji, o eliminarlo de `apps.json`.
- **🖌️ Panel de Apariencia (`Personalizar`):** Permite editar en tiempo real el título y subtítulo principal, los textos de la sección y seleccionar entre **10 paletas de acento** (*Naranja Studio, Ámbar Solar, Lima Eléctrico, Esmeralda, Cian Turquesa, Azul Cobalto, Índigo Neón, Violeta Real, Magenta Vivo y Carmesí Coral*).
- **👁️ Modo Lectura sin Token:** Cualquier navegador o dispositivo que abra la URL pública cargará automáticamente las herramientas y la personalización guardadas en `apps.json`.

---

## 🚀 Puesta en marcha y configuración de GitHub

### 1. Activar GitHub Pages
1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment → Source**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/ (root)`.

### 2. Generar un Personal Access Token (PAT)
1. Dirígete a [**GitHub Personal Access Tokens (Fine-grained)**](https://github.com/settings/personal-access-tokens).
2. En **Repository access**, marca **Only select repositories** → `fotovideorostik/hub-apps`.
3. En **Permissions → Repository permissions**, configura:
   - **Contents:** `Read and write` *(GitHub habilitará automáticamente Metadata: Read-only)*.

> [!IMPORTANT]
> Si el token solo dispone de permisos de lectura, GitHub devolverá el error `Resource not accessible by personal access token` al intentar añadir herramientas, editar accesos o guardar cambios de apariencia.

### 3. Conectar la llave en la aplicación
1. Entra en <https://fotovideorostik.github.io/hub-apps/>.
2. Pulsa el botón **GitHub** en la barra superior (o **Introducir PAT** en el banner inicial) e introduce tu token PAT (se almacena exclusivamente en el `localStorage` local de tu navegador).

---

## 🛠️ Uso diario y administración

1. **Añadir una nueva herramienta:** Pulsa **Añadir App** (en escritorio) o el botón flotante **`+`** (en móvil), escribe el nombre, pega la URL y elige un emoji o selecciona uno de los accesos rápidos.
2. **Editar o borrar accesos:** Pulsa **Editar** en la barra superior y toca cualquier tarjeta (o su icono de lápiz) para actualizar sus datos, o pulsa la **`X`** roja para retirarla.
3. **Cambiar textos y color de acento:** Abre **Personalizar**, ajusta los títulos o subtítulos y selecciona cualquiera de los **10 colores** disponibles con vista previa inmediata.

> [!TIP]
> Si es la primera vez que conectas tu token y aún no existe `apps.json` en tu repositorio, **Hub Apps** lo creará automáticamente en la raíz de la rama `main` junto con tus herramientas iniciales y ajustes de diseño.

---

## 📁 Estructura del repositorio

```text
hub-apps/
├── index.html      # Aplicación web completa (UI Studio, cliente API GitHub y gestor de personalización)
├── apps.json       # Base de datos persistente con los accesos a WebApps, títulos y color de acento
├── manifest.json   # Manifiesto PWA para instalación como aplicación en dispositivos móviles
└── README.md       # Documentación del proyecto
```
