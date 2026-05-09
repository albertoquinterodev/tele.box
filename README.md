# 🌌 EurekUp
Ecosystem que unifica mensajería instantánea y almacenamiento líquido en una interfaz Bento-Grid. Gestión de archivos mediante permisos dinámicos en tiempo real, canales con Cloud Explorer integrado y arquitectura de datos optimizada para evitar duplicidad. Minimalismo, velocidad y control total.

Este es un archivo `README.md` profesional, estructurado para un repositorio de GitHub de alto nivel, reflejando una arquitectura moderna y una visión de producto clara.

---

# 🌌 EurekUp | Liquid Storage & Messaging Hybrid

**EurekUp** no es solo una herramienta de comunicación; es un ecosistema de **almacenamiento líquido**. Diseñada bajo la premisa de eliminar la fricción entre el envío de archivos y la gestión de la nube, EurekUp permite que tus datos fluyan entre chats y repositorios personales sin duplicidad, basándose en un sistema dinámico de permisos en tiempo real.

## 🚀 Visión General

En el flujo de trabajo tradicional, compartir un archivo significa duplicarlo. En **EurekUp**, los archivos existen en una "Capa Global". Al compartir un archivo en un chat, no envías un objeto, sino que otorgas una **lente de acceso**.

### Pilares del Proyecto:

* **Bento-Grid UI:** Interfaz ultra-moderna inspirada en el diseño SaaS de 2026.
* **Liquid Storage Logic:** Repositorio centralizado con propagación de permisos `authorizedIDs`.
* **Dual-Pane Workflow:** Visualización simultánea de chat y Cloud Explorer.
* **Context-Aware Permissions:** Los miembros de un canal acceden automáticamente a los archivos depositados en él.

---

## 🛠️ Características Principales

### 1. Unified Dashboard & Navigation

* **Sidebar Inteligente:** Acceso instantáneo a `Mi Unidad`, `DMs`, `Canales` y `Ajustes`.
* **Dynamic Viewports:** Cambio de contexto suave con animaciones de 60fps.

### 2. Mensajería con ADN de Nube

* **Arrastrar y Vincular:** Arrastra archivos desde tu unidad a cualquier burbuja de chat.
* **Vistas Filtradas:** Cada canal posee una pestaña de "Archivos" que actúa como un espejo del almacenamiento global filtrado por ese contexto.
* **Previsualización Nativa:** Visualizador integrado para PDFs, imágenes y bloques de código (Monaco Editor lite) sin recargar la página.

### 3. Cloud Explorer Integrado

* **Panel Lateral Derecho:** Abre el explorador de archivos del grupo mientras mantienes la conversación activa.
* **Mirror Folders:** Comparte carpetas privadas manteniendo el control total (CRUD) mientras los demás usuarios solo poseen permisos de lectura/descarga.

### 4. Simulación de Backend (Local-First)

* Sistema de **Base de Datos Simulada (JSON)** que gestiona la lógica de permisos.
* Indicadores de estado: *Enviado*, *Leído* y *Progreso de Carga*.

---

## 💻 Stack Tecnológico

* **Frontend:** React 19+ / Next.js (App Router).
* **Estilos:** Tailwind CSS con arquitectura de diseño basado en variables para Modo Oscuro/Claro.
* **Iconografía:** Lucide React (estilo minimalista).
* **Estado:** TanStack Query + Zustand para la gestión del "Almacenamiento Líquido".
* **Animaciones:** Framer Motion.

---

## 🧪 Pruebas de Estrés (Auto-Verificación)

Para garantizar que la implementación cumple con los estándares de alta fidelidad, se deben validar los siguientes flujos:

| Prueba | Acción | Resultado Esperado |
| --- | --- | --- |
| **Flujo de Vínculo** | Arrastrar archivo de 'Nube' a 'Chat' | Se crea burbuja con preview; el archivo NO se duplica en la DB. |
| **Persistencia Global** | Subir en Canal A y navegar a Unidad | El archivo debe aparecer en Mi Unidad pero NO en el Canal B. |
| **Visualización** | Click en imagen/PDF | Apertura en Modal/Panel lateral con overlay suave. |
| **Adaptive UI** | Activar Modo Oscuro | Transición perfecta de colores, incluyendo bordes de tablas y modales. |

---

## 📦 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/eurekup.git

# Instalar dependencias
npm install

# Iniciar entorno de desarrollo
npm run dev

```

---

## 📐 Arquitectura de Datos (Liquid Logic)

El sistema opera bajo un esquema de permisos dinámicos:

```json
{
  "fileId": "f-123",
  "ownerId": "user-01",
  "authorizedIDs": ["user-01", "channel-alpha", "direct-chat-beta"],
  "metadata": { "name": "Project_Draft.pdf", "size": "2.4MB" }
}

```

*Cuando un archivo se mueve a un canal, el ID del canal se añade al array `authorizedIDs`, permitiendo que la vista filtrada lo renderice instantáneamente.*

---

## 🎨 Guía de Estilo

* **Color de Acento:** `#6366f1` (Indigo/Violeta Eléctrico).
* **Superficies:** Grises neutros (`#F9FAFB` en Light / `#111827` en Dark).
* **Radio de Borde:** `12px` para tarjetas estilo Bento.

---

Desarrollado con ❤️ por el equipo de **EurekUp** - *Haciendo que tus archivos fluyan.*
