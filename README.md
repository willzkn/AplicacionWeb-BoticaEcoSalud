# 📦 Proyecto Integrador - 🩺 Aplicacion-Web-Botica

Aplicación Web Botica es un sistema académico desarrollado como parte del Proyecto Integrador de la carrera de Ingeniería de Sistemas, orientado a la gestión automatizada de procesos de inventario, compras, ventas y reportes.
El objetivo principal es automatizar procesos de inventario, compras, ventas y reportes en la empresa EcoSalud, aplicando principios de programación estructurada y modelado de procesos BPMN.

---

## 🎯 Objetivos del Proyecto

- Desarrollar un sistema modular que automatice los procesos de inventario, compras, ventas y reportes.
- Aplicar principios de programación estructurada y modelado de procesos BPMN.
- Documentar el desarrollo técnico y académico con precisión y claridad.

---

## 🧠 Descripción General

Este proyecto busca optimizar la gestión interna de una empresa ficticia mediante la implementación de un sistema informático dividido en módulos funcionales. Cada módulo representa un proceso clave del negocio, modelado con BPMN y especificado en XML, siguiendo buenas prácticas de diseño y documentación.

---

## 🛠️ Tecnologías y Herramientas Utilizadas

- **Backend:** Java 17, Spring Boot 3, Spring Security, JPA
- **Frontend:** React 18, React Router, Axios
- **Pagos:** Mercado Pago (Checkout Pro)
- **Monitoreo:** Prometheus y Grafana
- **Contenedores:** Docker y Docker Compose
- **IDE:** VSCode
- **Documentación:** Markdown, GitHub
- **Planificación:** Gantt en Excel
- **Base de datos:** MySQL
- **Gestión de versiones:** Git y GitHub

---

## 🗂️ Estructura Modular del Sistema

El sistema se divide en los siguientes módulos:

- **Inventario:** Registro, actualización y consulta de productos.
- **Compras:** Gestión de proveedores y adquisiciones.
- **Ventas:** Registro de clientes y transacciones comerciales.
- **Reportes:** Generación de informes por módulo y exportación de datos.

Cada módulo está diseñado para ser independiente y reutilizable, respetando principios de encapsulamiento y separación de responsabilidades.

---

## 📋 Requerimientos Funcionales

| Código | Descripción                                                                 |
|--------|------------------------------------------------------------------------------|
| RF1    | El sistema permite al cliente registrarse y crear una cuenta de usuario.    |
| RF2    | El sistema permite iniciar sesión con credenciales válidas.                 |
| RF3    | El sistema muestra al cliente un catálogo digital de productos disponibles. |
| RF4    | El sistema valida en tiempo real la disponibilidad de productos en el inventario. |
| RF5    | El sistema permite agregar productos al carrito de compras.                 |
| RF6    | El sistema permite seleccionar métodos de pago disponibles.                 |
| RF7    | El sistema permite elegir el tipo de entrega: domicilio o recogida en tienda. |
| RF8    | El sistema genera un comprobante de pago electrónico (boleta o factura).    |
| RF9    | El sistema notifica al personal de la botica los pedidos confirmados para su preparación. |

---

## 🛡️ Requerimientos No Funcionales

| Código | Descripción                                                                 |
|--------|------------------------------------------------------------------------------|
| RNF1   | El sistema debe estar disponible de manera continua para los usuarios.      |
| RNF2   | El sistema debe realizar copias de seguridad automáticas para no perder información. |
| RNF3   | El sistema debe ser fácil de usar y comprensible para cualquier usuario.     |
| RNF4   | El sistema debe responder de forma rápida al realizar búsquedas o compras.   |
| RNF5   | El sistema debe permitir actualizaciones sin afectar el servicio.            |
| RNF6   | El sistema debe funcionar correctamente en distintos navegadores y celulares.|
| RNF7   | El sistema debe proteger la información de los usuarios con métodos de seguridad confiables. |
| RNF8   | El sistema debe poder crecer y atender a más usuarios sin problema.          |
| RNF9   | El sistema debe cumplir con las normas de privacidad y cuidado de datos personales. |
| RNF10  | El sistema debe contar con un diseño atractivo y ordenado que facilite la navegación. |

---

## ⚙️ Instalación y ejecución

### Requisitos

- Java 17 y Maven (o el wrapper `mvnw` incluido)
- Node.js 18 o superior
- MySQL 8 (por ejemplo, el de XAMPP)
- Docker (opcional, para levantar todo con monitoreo)

### 1. Base de datos

1. Inicia MySQL y crea la base `botica`.
2. Ejecuta el script [`docs/script-completo-corregido.md`](docs/script-completo-corregido.md) (o restaura el respaldo [`docs/backup/botica - Backup.sql`](docs/backup/)).

### 2. Variables de entorno

Copia [`.env.example`](.env.example) como `.env` y completa los valores. Las credenciales (correo, Mercado Pago, base de datos) **no se guardan en el código**; el backend las lee del entorno.

### 3. Backend (Spring Boot)

```bash
cd botica-backend
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

La API queda en `http://localhost:8080/api`.

### 4. Frontend (React)

```bash
cd Botica-FrontEnd
npm install
npm start
```

La aplicación abre en `http://localhost:3000`.

### Con Docker

```bash
docker compose up --build
```

| Servicio | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8081 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 |

---

## 🗂️ Estructura del repositorio

```
Botica-FrontEnd/    Interfaz en React (catálogo, carrito, pagos, panel de administración)
botica-backend/     API REST en Spring Boot (usuarios, productos, pedidos, Mercado Pago, correo)
config/             Configuración de Prometheus
docs/               Script de base de datos, respaldos y diagramas
docker-compose.yml  Frontend + backend + Prometheus + Grafana
```

---

## 📊 Diagramas  

**Diagrama de Procesos (BPMN)**  

![diagrama-de-procesos-a-implementar](docs/diagrama%20de%20procesos%20a%20implementar.png)  

**Diagrama Lógico de la Base de Datos**  

![diagrama-logico](docs/diagrama%20logico.png)  

---

## 📋 Responsabilidades del equipo

| Nombre |  Rol  | Funciones | 
|:-----|:--------:|:--------:|
| Samanta Córdova   | Full Stack | Gestionar todo el ciclo de vida del desarrollo.|
| Jennifer Paredes   | Backend|Crear y gestionar servicios backend para que se comunique de manera eficiente con el servidor.|
| Piero Ferrel   | Full Stack |Desarrollar tanto el frontend como el backend.|
| William Moreno   |  Frontend |Diseñar y desarrollar la interfaz de usuario.|
| Alexander Macalopu   | Full Stack |Crear herramientas administrativas para gestionar usuarios y contenido.|
| Eloy Guillen   |  Frontend |Diseñar y desarrollar la interfaz de usuario.|

---

## 📜 Licencia

Este proyecto se desarrolló con fines académicos. Puedes usar el código como referencia bajo licencia MIT.


