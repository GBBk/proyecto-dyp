# Gestión Integral Fitness — tesis de grado

Aplicación web para la gestión de un gimnasio, desarrollada como tesis de la Licenciatura en Informática (Universidad Siglo 21, 2024).

Es la primera versión del sistema. La versión actual, rehecha con Supabase y desplegada, está en [GBBk/depysal](https://github.com/GBBk/depysal).

## Funcionalidades

**Administrador**
- Gestión de usuarios y membresías.
- Biblioteca de ejercicios, creación de rutinas y asignación a cada socio.
- Gráfico de los ejercicios más usados (Chart.js).

**Socio**
- Rutina asignada e historial de series y repeticiones.
- Seguimiento del progreso y estado de la membresía.
- Calculadora de repetición máxima (RM).

**General**
- Mensajería privada en tiempo real entre usuarios (Socket.io).
- Autenticación con JWT y contraseñas hasheadas con bcrypt; sesiones guardadas en MySQL.

## Stack

- **Cliente:** React · TypeScript · Vite · React Router · Chart.js · Socket.io client
- **Servidor:** Node.js · Express · MySQL · Socket.io · JWT · bcrypt · express-session

## Estructura

```
client/   aplicación React
server/   API REST con Express
```

## Cómo correrlo

Necesita Node.js y una base MySQL local.

```bash
# servidor
cd server
npm install
cp .env.example .env   # completar con los datos de tu base MySQL y un SESSION_SECRET
node app.js

# cliente (en otra terminal)
cd client
npm install
npm run dev
```

## Autor

Benjamín Bernardi Gimenez · [GitHub](https://github.com/GBBk)
