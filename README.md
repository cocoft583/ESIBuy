# ESIBuy

[![CI](https://github.com/cocoft583/ESIBuy/actions/workflows/ci.yml/badge.svg)](https://github.com/cocoft583/ESIBuy/actions/workflows/ci.yml)

**ESIBuy** es una plataforma web de comercio electrónico en la que los usuarios registrados buscan, consultan, compran y valoran productos en un entorno seguro, escalable y accesible desde cualquier navegador.

Es la práctica académica integrada de cuatro asignaturas de la Escuela Superior de Informática (UCLM): Gestión de Proyectos Software, Seguridad de Sistemas Software, Procesos de Ingeniería del Software y Calidad de Sistemas Software. Se desarrolla con SCRUM a lo largo del cuatrimestre, con revisiones periódicas de los profesores.

**Demo:** [esibuy.onrender.com](https://esibuy.onrender.com)

> La demo usa el plan gratuito de Render: si lleva un rato sin uso, el backend puede tardar un par de minutos en despertar la primera vez.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Stack](#stack)
- [Arquitectura](#arquitectura)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Puesta en marcha en local](#puesta-en-marcha-en-local)
- [Pruebas y calidad](#pruebas-y-calidad)
- [Seguridad](#seguridad)
- [CI/CD y despliegue](#cicd-y-despliegue)
- [Cómo contribuir](#cómo-contribuir)
- [Uso de IA generativa](#uso-de-ia-generativa)
- [Documentación](#documentación)

## Funcionalidades

El acceso se controla con **RBAC** (control de acceso basado en roles). Hay tres roles:

| Rol | Qué puede hacer |
|---|---|
| **Cliente** (Estándar o Premium) | Buscar y filtrar productos (categoría, precio, valoración, disponibilidad), ver su detalle, gestionar el carrito, hacer pedidos, consultar el historial, cancelar pedidos cuando se puede, seguir el envío, gestionar direcciones y métodos de pago, guardar listas de deseos y valorar los productos que ha comprado. |
| **Vendedor** | Dar de alta, modificar, consultar, activar, desactivar y eliminar sus productos; gestionar precios, stock, disponibilidad, ofertas y los pedidos de sus productos; consultar estadísticas de ventas, valoraciones y stock. |
| **Administrador** | Gestionar usuarios (crear otros administradores, consultar, modificar, activar, desactivar y eliminar), categorías e incidencias, y supervisar en modo solo lectura los productos y pedidos de los vendedores. |

Comunes a todos: registro, inicio de sesión con segundo factor, recuperación de contraseña, perfil y preferencias.

## Stack

| Capa | Tecnologías |
|---|---|
| Backend | Java 25, Spring Boot 4.1.1 (Maven), Spring Web MVC, Spring Security, Spring Data MongoDB, Validation, Lombok |
| Frontend | React 19, Vite 8, JavaScript, React Router, Fluent UI |
| Base de datos | MongoDB Atlas |
| Pruebas | JUnit y Testcontainers (backend); Vitest, React Testing Library y MSW (frontend) |
| Calidad | SonarQube y SonarLint, JaCoCo, ESLint |
| CI/CD | GitHub Actions, Azure Pipelines y Render |
| Gestión | SCRUM con Azure Boards |

## Arquitectura

Se combinan tres estilos complementarios, cada uno a un nivel distinto, más el patrón Repository:

1. **Cliente-Servidor.** El navegador (React) habla con el backend (Spring Boot) por HTTPS. El frontend nunca accede a la base de datos.
2. **MVC.** El controlador recibe la petición, valida la entrada, delega en un caso de uso y devuelve JSON. No contiene lógica de negocio.
3. **Hexagonal por módulos funcionales.** Cada funcionalidad es un módulo con su propio hexágono: dominio, aplicación e infraestructura.
4. **Repository.** El núcleo accede a los datos a través de puertos de salida, así que el dominio y la aplicación no dependen de MongoDB ni de Spring Data.

```
es.uclm.esibuy.backend
├── usuarios
│   ├── domain              Entidades, objetos de valor y excepciones de negocio (Java puro)
│   ├── application
│   │   ├── port.in         Casos de uso que ofrece el módulo
│   │   ├── port.out        Lo que necesita del exterior (persistencia, correo...)
│   │   └── service         Implementación de los casos de uso
│   └── infrastructure
│       ├── adapter.in.web  Controladores REST y DTO
│       └── adapter.out     Adaptadores de MongoDB, correo, etc.
├── productos, pedidos, carrito, categorias, deseos, direcciones,
│   metodospago, valoraciones, estadisticas, incidencias, preferencias
└── shared                  Seguridad, errores y configuración transversales
```

Las dependencias apuntan siempre hacia el dominio, y un módulo solo usa de otro sus puertos de entrada. Las reglas completas están en [`CLAUDE.md`](CLAUDE.md#arquitectura).

## Estructura del repositorio

```
.
├── backend/                  API Spring Boot (Maven, con wrapper mvnw)
├── frontend/                 SPA React + Vite
│   └── docs/                 Diseño de las pantallas por historia de usuario y guías del frontend
├── docs/                     Requisitos, calidad, seguridad, despliegue y uso de IA
├── .github/workflows/ci.yml  CI de GitHub Actions
├── azure-pipelines*.yml      Pipelines de Azure (tests, SonarQube y despliegue)
└── render.yaml               Blueprint de Render
```

## Puesta en marcha en local

### Requisitos

- JDK 25
- Node.js 22
- Docker (solo para los tests del backend, que levantan MongoDB con Testcontainers)
- Una base de datos MongoDB (el equipo usa Atlas)

### Backend

El backend lee su configuración de variables de entorno. **Ninguna se guarda en el repositorio** y, sin las obligatorias, la aplicación no arranca.

| Variable | Obligatoria | Para qué |
|---|---|---|
| `MONGODB_URI` | Sí | URI de conexión a MongoDB (base `EsiBuy`) |
| `ESIBUY_PAGOS_CLAVE_CIFRADO` | Sí | Clave AES-256 en Base64 (32 bytes) para cifrar los datos de pago |
| `ESIBUY_TOTP_CLAVE_CIFRADO` | Sí | Clave AES-256 en Base64 (32 bytes, distinta de la anterior) para cifrar el secreto TOTP |
| `BREVO_SMTP_KEY` | Sí | SMTP key de Brevo para enviar los códigos por correo |
| `VIRUSTOTAL_API_KEY` | Sí | API key de VirusTotal para analizar las imágenes que se suben |
| `ESIBUY_MAIL_PUERTO` | No (`587`) | Puerto SMTP |
| `ESIBUY_SESION_INACTIVIDAD` | No (`15m`) | Tiempo de inactividad que cierra la sesión |
| `PORT` | No (`8080`) | Puerto del servidor |

Las claves de cifrado se generan con:

```bash
openssl rand -base64 32
```

Con las variables definidas:

```bash
cd backend
./mvnw spring-boot:run
```

El servidor queda en `http://localhost:8080`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Vite sirve la aplicación en `http://localhost:5173` y reenvía `/api` al backend de `localhost:8080`.

En desarrollo, `frontend/.env.development` activa por defecto los **mocks de MSW** (`VITE_USE_MOCKS=true`), que simulan la API sin necesidad de backend. Para usar el backend real, pon la variable a `false` y reinicia `npm run dev`. Más detalle en [`frontend/docs/mocks-msw.md`](frontend/docs/mocks-msw.md).

## Pruebas y calidad

| Comando | Dónde | Qué hace |
|---|---|---|
| `./mvnw test` | `backend/` | Tests JUnit (necesita Docker) |
| `./mvnw verify` | `backend/` | Tests e informe de cobertura de JaCoCo; falla si la cobertura de líneas baja del 60 % |
| `npm run lint` | `frontend/` | ESLint |
| `npx vitest run` | `frontend/` | Tests de Vitest en una sola ejecución (`npm test` los deja en modo watch) |
| `npm run test:coverage` | `frontend/` | Tests e informe de cobertura LCOV |

Objetivos de calidad del proyecto:

- Al menos el 50 % de las funcionalidades desarrolladas con **TDD**.
- Cobertura de al menos el **60 %** y código duplicado por debajo del **10 %**.
- **Cero** bugs, defectos y vulnerabilidades bloqueantes o críticos en SonarQube.
- Cada test lleva un `@DisplayName` con el ID de su caso de prueba (`HU<n>-CP<nn>: ...`), trazado en la [matriz de trazabilidad](docs/calidad/matriz-trazabilidad.md).

## Seguridad

- **RBAC con mínimo privilegio en dos niveles**: reglas por ruta en Spring Security y `@PreAuthorize` en cada caso de uso, con denegación por defecto. Un acceso sin permiso responde 403 con el código `ACCESS_DENIED`. Ver [`docs/seguridad/seguridad-capa-negocio.md`](docs/seguridad/seguridad-capa-negocio.md).
- **Autenticación con varios factores** y política de contraseñas segura; las contraseñas se guardan con hash.
- **Cifrado de campos sensibles** en la base de datos (AES-256): datos de pago y secretos TOTP nunca en claro.
- Sesión con cookie `SameSite=Strict`, protección CSRF y cierre por inactividad.
- Análisis antivirus de las imágenes subidas con VirusTotal.
- HTTPS obligatorio en el despliegue.
- Análisis y Gestión de Riesgos conforme a ISO/IEC 27001:2022 y principios de CCN-CERT BP/28.

## CI/CD y despliegue

- **CI (GitHub Actions).** En cada push y PR a `develop` o `main`: `mvn -B verify` en el backend (tests y umbral de cobertura) y lint y build en el frontend.
- **Azure Pipelines.** Ejecuta los tests y el análisis de SonarQube, esperando al Quality Gate.
- **CD (Render).** Render no despliega por su cuenta: cuando un cambio llega a `main` y el pipeline de SonarQube pasa los tests y el Quality Gate, llama a los Deploy Hooks de Render.
  - Frontend: Static Site en [esibuy.onrender.com](https://esibuy.onrender.com), que reenvía `/api/*` al backend.
  - Backend: Web Service con Docker ([`backend/Dockerfile`](backend/Dockerfile)) en `esibuy-backend.onrender.com`.

Guía completa en [`docs/despliegue/render.md`](docs/despliegue/render.md).

## Cómo contribuir

- **Git flow.** Las ramas parten de `develop` y los PR apuntan a `develop`; `develop` se integra en `main`, que es lo que se despliega.
- **Ramas:** `tipo/descripcion`, por ejemplo `feature/US12-T45-alta-producto-service` (se recomienda incluir la historia y la task de Azure Boards).
- **Commits:** `tipo(area): descripción AB#<id>`, con el ID real del work item de Azure Boards.
- Antes de cada commit, `./mvnw test` en verde. Antes de cada PR, revisión con SonarLint/SonarQube y `npm run lint` si se toca el frontend.
- Los PR usan la plantilla [`.github/pull_request_template.md`](.github/pull_request_template.md) y, si tocan tests, actualizan la matriz de trazabilidad en el mismo PR.

## Uso de IA generativa

El equipo usa **Claude Code** como herramienta de IA agéntica en backend y frontend, incluida la propuesta y revisión de casos de prueba. Todo lo generado con IA lo revisa, entiende, adapta y prueba una persona antes de integrarlo. Las instrucciones que guían su uso están en [`CLAUDE.md`](CLAUDE.md) y la política en [`docs/ia/politica-uso-ia.md`](docs/ia/politica-uso-ia.md).

## Documentación

| Documento | Contenido |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Arquitectura, convenciones y reglas de trabajo del proyecto |
| [`docs/requisitos/`](docs/requisitos/) | Enunciado de la práctica y requisitos de seguridad |
| [`docs/calidad/matriz-trazabilidad.md`](docs/calidad/matriz-trazabilidad.md) | Matriz de casos de prueba e historias de usuario |
| [`docs/seguridad/seguridad-capa-negocio.md`](docs/seguridad/seguridad-capa-negocio.md) | Seguridad en la capa de negocio (RBAC en los casos de uso) |
| [`docs/despliegue/render.md`](docs/despliegue/render.md) | Despliegue continuo en Render |
| [`docs/ia/politica-uso-ia.md`](docs/ia/politica-uso-ia.md) | Política de uso de IA generativa |
| [`frontend/docs/`](frontend/docs/) | Diseño de las pantallas por historia de usuario, mocks y cobertura |
