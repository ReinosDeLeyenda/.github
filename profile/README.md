# ⚔️ Reinos de Leyenda — Desarrollo y Herramientas

Bienvenido al repositorio oficial de **Reinos de Leyenda**. Aquí encontrarás nuestro ecosistema de software abierto dividido en dos áreas principales: **plugins ultraligeros y de seguridad para WordPress** y **herramientas de escritorio y addons para World of Warcraft (3.3.5a)**.

---

## 🌐 Plugins para WordPress

### 1. [mi-shortcodes-ligero](https://github.com)
Alternativa rápida y sin sobrecarga para maquetar contenido mediante shortcodes (`[su_row]`, `[su_column]`, `[su_box]`, botones, etc.). Incluye un **Editor Visual WebView** con vista previa en tiempo real, selector de columnas y paletas de color predefinidas.

![Editor Visual - Mi Shortcodes Ligero](assets/mi-shortcodes-ligero.png)

---

### 2. [mi-contacto-ligero](https://github.com)
Alternativa minimalista a WPForms diseñada para consumir los mínimos recursos posibles. Permite crear formularios personalizados con campos dinámicos (texto, email, áreas de texto, selectores, textos informativos) y cumplimiento integrado de **GDPR**.

![Configuración - Mi Contacto Ligero](assets/mi-contacto-ligero.png)

---

### 3. [bloqueo-admin-pais](https://github.com)
Plugin avanzado de seguridad, auditoría y *hardening* para WordPress. Controla y filtra el acceso al panel de administración y rutas críticas (`/wp-login.php`, `/xmlrpc.php`, API REST) mediante geolocalización por país, ASN/proveedores, integración con AbuseIPDB/IP2Location y panel de estadísticas en tiempo real.

![Panel de Control - Bloqueo Admin País](assets/bloqueo-admin-pais.png)

---

## 🎮 Herramientas y Addons para WoW (3.3.5a)

### 4. [launcher](https://github.com)
Lanzador oficial para **Reinos de Leyenda WoW 3.3.5a**. Incluye:
* **Gestor de cuentas seguro:** Almacenamiento cifrado mediante *Windows DPAPI* para inicio de sesión automático.
* **Multiperfil y Addons:** Gestión de múltiples clientes, cambio rápido de `realmlist.wtf`, limpieza de caché y descarga directa de addons desde GitHub.
* **Modo Multiboxing:** Configurador visual de cuadrícula (hasta 16 clientes simultáneos) con ajuste automático de resolución y asignación de cuentas.

| Ajustes, Cuentas y Noticias | Configurador Multiboxing |
| :---: | :---: |
| ![Launcher Reinos de Leyenda](assets/launcher-1.png) | ![Multiboxing Reinos de Leyenda](assets/launcher-2.png) |

---

### 5. [SimpleWoW_py](https://github.com)
Cliente de chat ligero desarrollado en **Python** (port de *SimpleWoW*). Permite conectarse directamente al *Auth Server* y canales del juego sin necesidad de abrir el cliente completo de World of Warcraft, con soporte para guardado cifrado de credenciales.

![SimpleWoW Chat](assets/simplewow-py.png)

---

### 6. [addons](https://github.com)
Colección de addons optimizados y adaptados en **Lua** para mejorar la experiencia de juego en la versión **3.3.5a** de World of Warcraft, integrables directamente desde nuestro Launcher.
