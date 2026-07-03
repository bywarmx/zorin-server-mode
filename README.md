# Zorin Server Mode 🚀

Este script en Bash permite configurar rápidamente tu instalación de **Zorin OS**, **Ubuntu** o **Debian** en un servidor sin interfaz gráfica (headless) de bajo consumo, desactivando el entorno de escritorio y configurando el inicio de sesión automático (autologin) en la terminal (TTY1).

El proceso es **100% reversible** en cualquier momento.

---

## ⚡ ¿Qué hace este script?

1. **Desactiva el Entorno Gráfico (GUI):** Configura `systemd` para arrancar en modo consola (`multi-user.target`), liberando memoria RAM (entre 1 GB y 2 GB) y reduciendo la carga de CPU y el consumo de energía.
2. **Configura Autologin en Consola:** Permite iniciar sesión automáticamente en `tty1` con tu usuario habitual tras el encendido.
3. **Fácil Reversión:** Permite restaurar el entorno gráfico habitual (`graphical.target`) y eliminar las reglas de autologin con un solo comando.

---

## 🚀 Instalación y Ejecución Rápida

Puedes ejecutar el script directamente sin clonar el repositorio:

```bash
curl -sSL https://raw.githubusercontent.com/bywarmx/zorin-server-mode/main/zorin-server-mode -o /tmp/zorin-server-mode && chmod +x /tmp/zorin-server-mode && sudo /tmp/zorin-server-mode && rm /tmp/zorin-server-mode
```

O clonando el repositorio:

```bash
git clone https://github.com/bywarmx/zorin-server-mode.git
cd zorin-server-mode
chmod +x zorin-server-mode
sudo ./zorin-server-mode
```

---

## 🛠️ Modos de Uso

El script soporta argumentos para facilitar su automatización:

* **Menú Interactivo:**
  ```bash
  sudo ./zorin-server-mode
  ```
* **Activar Modo Servidor:**
  ```bash
  sudo ./zorin-server-mode enable
  ```
* **Desactivar Modo Servidor (Restaurar Escritorio):**
  ```bash
  sudo ./zorin-server-mode disable
  ```
* **Ver Estado Actual:**
  ```bash
  sudo ./zorin-server-mode status
  ```
* **Ver Ayuda:**
  ```bash
  sudo ./zorin-server-mode help
  ```

---

## 🔒 Consideraciones de Seguridad
Al activar el inicio de sesión automático (autologin) en consola, cualquier persona con acceso físico al equipo (conectando teclado y monitor) tendrá acceso directo a tu sesión sin introducir contraseña. Úsalo en entornos domésticos o de desarrollo seguro.
