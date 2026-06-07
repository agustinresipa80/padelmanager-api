# PadelManager API

JSON Server para el proyecto PadelManager.

## Recursos disponibles

| Endpoint | Descripción |
|---|---|
| GET /users | Lista de usuarios |
| GET /tournaments | Lista de torneos |
| GET /players | Lista de jugadores/parejas |
| GET /matches | Lista de partidos |

Todos los endpoints soportan GET, POST, PUT, PATCH y DELETE.

## Correr localmente

```bash
npm install
npm start
# API disponible en http://localhost:3000
```

## Deploy en Railway

1. Subir esta carpeta a un repo de GitHub
2. Entrar a railway.app y conectar el repo
3. Railway detecta el package.json y despliega automáticamente
