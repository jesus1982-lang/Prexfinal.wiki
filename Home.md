## 🏠 Infraestructura del Proyecto – Analizador de URLs

### 🌐 Descripción General

Este proyecto implementa una API REST en Python para analizar URLs, guardar resultados en una base de datos SQLite y exponer la base vía interfaz web. Todo el sistema fue diseñado con herramientas modernas y despliegue automatizado en la nube.

---

### 🧱 Componentes Principales

#### 🔹 1. Entorno Local (Desarrollo)

| Componente         | Descripción                                  |
| ------------------ | -------------------------------------------- |
| Git                | Control de versiones local del código.       |
| Visual Studio Code | IDE para desarrollo y testing.               |
| Python             | Lenguaje principal del backend.              |
| SQLite             | Base de datos embebida utilizada localmente. |

---

#### 🔹 2. GitHub

* Hospeda el repositorio del proyecto.
* Contiene el pipeline CI con GitHub Actions para:

  * Construir la imagen de Docker.
  * Subirla automáticamente a Docker Hub tras cada `merge` a `main`.

---

#### 🔹 3. DockerHub

* Almacén de imágenes Docker.
* Imagen publicada: `jmercadot/analizador-api:latest`

---

#### 🔹 4. AWS – Servidor de Producción (Ubuntu)

Servidor EC2 con:

* Docker y Docker Compose.
* **Portainer** para gestión visual de contenedores.

Stack desplegado:

| Contenedor       | Rol                                   |
| ---------------- | ------------------------------------- |
| `analizador-api` | API REST con FastAPI y SQLAlchemy.    |
| `sqlite-web`     | Interfaz web para visualizar la base. |

---

### ♻️ Flujo CI/CD (Automatización)

```plaintext
[Local Dev] → Commit a GitHub → GitHub Actions (Build + Push) → DockerHub
         ⤳ Portainer en AWS → Pull de imagen → Despliegue con Docker Compose
```

---

### 🌐 Red y Seguridad

* ⚙️ **Firewall AWS:** puertos habilitados: `5000`, `8080`, `9000`, `22`.
* 🌍 La API es accesible públicamente (según reglas de seguridad).
* 🔒 SQLite expuesta sólo en lectura vía `sqlite-web`.

---

### 📃 Persistencia

* Ambas apps comparten un volumen Docker llamado `analisis_sqlite`.
* La base `analisis.db` se crea automáticamente si no existe.
* `sqlite-web` accede en modo `read-only` para evitar corrupción.

---

###  Escalabilidad

Aunque el proyecto utiliza SQLite (local), está preparado para migrar a PostgreSQL u otro motor en caso de necesitar multiusuario o concurrencia avanzada.
