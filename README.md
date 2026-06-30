# 🌤️ Weather App - Módulo 8

## 📖 Descripción

Weather App es una aplicación desarrollada con **Vue 3** que permite consultar el clima de distintas localidades de la Región de Aysén utilizando una **API real (Open-Meteo)**.

La aplicación incorpora autenticación de usuarios, rutas protegidas, gestión de estado mediante Vuex, lugares favoritos, preferencias de temperatura, estadísticas climáticas y alertas meteorológicas.

---

## 🚀 Funcionalidades

- Consulta del clima actual mediante la API Open-Meteo.
- Pronóstico semanal de cada localidad.
- Búsqueda de localidades.
- Cambio de unidad de temperatura (°C / °F).
- Estadísticas automáticas del pronóstico semanal.
- Alertas meteorológicas según las condiciones del clima.
- Inicio y cierre de sesión.
- Rutas protegidas mediante Vue Router.
- Gestión del estado global con Vuex.
- Vista de lugares favoritos.
- Vista de preferencias del usuario.

---

## 👤 Usuario de prueba

**Usuario:**

```
admin
```

**Contraseña:**

```
1234
```

---

## 🛣️ Rutas del proyecto

| Ruta | Descripción |
|------|-------------|
| `/` | Página principal con la aplicación del clima |
| `/login` | Inicio de sesión |
| `/favoritos` | Lugares favoritos del usuario autenticado |
| `/preferencias` | Preferencias del usuario autenticado |

---

## 🛠️ Tecnologías utilizadas

- Vue 3
- Vue Router
- Vuex
- Vite
- JavaScript
- HTML5
- CSS3
- Fetch API
- Open-Meteo API

---

## 🌎 API utilizada

La aplicación obtiene la información meteorológica desde:

**Open-Meteo**

https://open-meteo.com/

---

## ⚙️ Instalación

Clonar el repositorio:

```bash
git clone https://github.com/IngridSol/weather-frontend-m8-vue.git
```

Ingresar al proyecto:

```bash
cd weather-frontend-m8-vue
```

Instalar dependencias:

```bash
npm install
```

Ejecutar el proyecto:

```bash
npm run dev
```

Abrir en el navegador:

```
http://localhost:5173/
```

---

## 📂 Estructura principal

```
src/
│
├── components/
├── router/
├── store/
├── views/
├── WeatherApp.vue
├── App.vue
└── main.js
```

---

## 🔐 Flujo de autenticación

1. El usuario accede a la vista de Login.
2. Ingresa sus credenciales.
3. La autenticación se almacena en Vuex.
4. Las rutas Favoritos y Preferencias solo pueden ser visitadas por usuarios autenticados.
5. Al cerrar sesión, Vuex elimina la información del usuario y las rutas vuelven a quedar protegidas.

---

## 📊 Funcionalidades implementadas

✅ API meteorológica real.

✅ Pronóstico semanal.

✅ Estadísticas automáticas.

✅ Alertas meteorológicas.

✅ Cambio de unidad de temperatura.

✅ Búsqueda de localidades.

✅ Inicio y cierre de sesión.

✅ Rutas protegidas.

✅ Vue Router.

✅ Vuex.

---

## 👩‍💻 Autora

**Ingrid Sol**

Proyecto desarrollado para el **Bootcamp Desarrollo de Aplicaciones Front-End Trainee V2.0** – Talento Digital para Chile.

---

## 📌 Repositorio GitHub

https://github.com/IngridSol/weather-frontend-m8-vue
