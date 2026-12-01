# 🎮 CritiQuest

**Descubre. Califica. Juega.**

CritiQuest es una aplicación web que permite explorar videojuegos, publicar reseñas, asignar calificaciones, gestionar favoritos y consultar rankings basados en las valoraciones de la comunidad.

El proyecto fue desarrollado para la asignatura de Bases de Datos NoSQL de la Universidad Distrital Francisco José de Caldas.

## Funcionalidades

- Registro e inicio de sesión de usuarios mediante JWT.
- Exploración y búsqueda de videojuegos mediante la API de RAWG.
- Creación, edición y eliminación de reseñas.
- Calificación de gráficos, jugabilidad, historia y sonido.
- Gestión de videojuegos favoritos.
- Rankings y estadísticas de valoraciones.
- Perfil de usuario.

## Tecnologías utilizadas

| Componente | Tecnologías |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Base de datos | MongoDB, Mongoose |
| Autenticación | JWT |
| API externa | RAWG API |
| Infraestructura | Docker, Docker Compose, Nginx |

## Base de datos NoSQL

MongoDB permite almacenar documentos con estructuras flexibles, gestionar las relaciones entre usuarios, videojuegos y reseñas, y calcular rankings y estadísticas mediante el Aggregation Framework.

El proyecto utiliza cuatro colecciones principales: `users`, `games`, `reviews` y `favorites`.

## Instalación y ejecución

### Requisitos

- Git.
- Docker Desktop (con Docker Compose), iniciado antes de ejecutar los comandos.
- Una clave de la API de [RAWG](https://rawg.io/apidocs).

### 1. Clonar el repositorio

```bash
git clone https://github.com/NicoXtreme/CritiQuest-BD-NoSQL.git
cd CritiQuest-BD-NoSQL
```

### 2. Configurar las variables de entorno

Desde la raíz del repositorio, copiar el archivo de ejemplo (PowerShell):

```powershell
Copy-Item backend/.env.example backend/.env
```

Editar `backend/.env` con los siguientes valores:

```env
PORT=3000
MONGODB_URI=mongodb://mongo:27017/critiquest
JWT_SECRET=tu_clave_secreta
JWT_EXPIRES_IN=1d
RAWG_API_KEY=tu_clave_rawg
```

Reemplazar los valores de ejemplo por credenciales propias. No publicar el archivo `.env` en GitHub.

### 3. Iniciar los contenedores

```bash
docker compose up --build -d
```

### 4. Verificar que los servicios estén funcionando

```bash
docker compose ps
```

Los tres servicios (frontend, backend y mongo) deben estar en ejecución. Si alguno falla, consultar los registros:

```bash
docker compose logs -f
```

Presionar `Ctrl+C` para salir de los registros sin detener los contenedores.

### 5. Acceder a la aplicación

| Servicio | Dirección |
| --- | --- |
| Frontend | http://localhost:8443 |
| Backend | http://localhost:3000 |

Abrir http://localhost:8443 en el navegador, registrar un usuario y comenzar a explorar videojuegos. MongoDB se inicia automáticamente y no requiere una instalación local adicional.

### 6. Detener y reiniciar la aplicación

Para detener los contenedores:

```bash
docker compose down
```

Los datos se conservan en el volumen de MongoDB. Para iniciar nuevamente la aplicación:

```bash
docker compose up -d
```

Si se modifica el código, ejecutar `docker compose up --build -d` para reconstruir las imágenes. Evitar `docker compose down -v` salvo que se desee eliminar también los datos almacenados.

## Integrantes

- Nicolás Francisco Ortiz Luna
- Andres Felipe Carvajal Forero

**Universidad Distrital Francisco José de Caldas**  
Ingeniería de Sistemas — Bases de Datos NoSQL
