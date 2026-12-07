# 🏆 Brothers Picks - Página de Acceso VIP (Frontend)

Bienvenido al repositorio de la página web oficial de **Brothers Picks**, la plataforma de pronósticos deportivos que dirige a los usuarios hacia nuestro canal de Telegram para recibir picks y apuestas profesionales con información exclusiva. Esta página ha sido diseñada para captar nuevos miembros de forma rápida y directa, con un diseño llamativo y optimizado para móviles.

🌐 **Sitio web:** [brotherspicks.lat](https://brotherspicks.lat)

## 🚀 Características Principales

* **Llamado a la acción directo:** Botón principal "¡ÚNETE GRATIS A MI CANAL!" que lleva al usuario al canal oficial de Telegram.
* **Contador regresivo:** Cuenta regresiva de 5 minutos que se reinicia automáticamente para generar sensación de urgencia.
* **Guía para nuevos usuarios:**
   * Enlaces de descarga de Telegram para quienes aún no lo tienen.
   * Acceso a Telegram en Google Play Store (Android).
   * Acceso a Telegram en Apple App Store (iOS).
* **Identidad de marca:** Logo oficial de Brothers Picks como imagen de perfil y favicon de la página.
* **Mensajes de valor:** Textos que destacan los pronósticos exclusivos gratuitos y las apuestas profesionales con información.

## 🛠️ Tecnologías Utilizadas

Esta página fue construida con herramientas simples y eficientes para garantizar una carga rápida y un despliegue sencillo:

* **HTML5:** Estructura de la página.
* **CSS3:** Estilos propios con diseño responsivo, adaptable a celulares, tablets y computadoras.
* **JavaScript (ES6+):** Lógica del contador regresivo, sin librerías adicionales.
* [Bootstrap 5.3](https://getbootstrap.com/): Sistema de rejilla y utilidades de diseño.
* [Font Awesome 6.5](https://fontawesome.com/): Iconos de Google Play y Apple.
* [Google Fonts](https://fonts.google.com/): Tipografías *Anton* y *Roboto*.

## 📁 Estructura del Proyecto

```
BrothersPicks/
├── index.html          # Página principal (HTML, CSS y JS)
├── BrotherPicks.jpeg   # Logo oficial y favicon
├── CNAME               # Dominio personalizado (brotherspicks.lat)
└── README.md           # Documentación del proyecto
```

## 🚀 Instalación y Despliegue Local

Al ser una página estática, no necesita instalar dependencias. Para verla en tu entorno local:

1. Clona el repositorio:

```
git clone https://github.com/Adriancas28/BrothersPicks.git
```

2. Entra a la carpeta del proyecto:

```
cd BrothersPicks
```

3. Abre `index.html` en tu navegador, o levanta un servidor local:

```
python3 -m http.server 8000
```

Luego visita `http://localhost:8000`.

## 🌍 Despliegue

El sitio se publica con **GitHub Pages** desde la rama `main`. El archivo `CNAME` apunta al dominio personalizado `brotherspicks.lat`, por lo que cada cambio que se fusiona en `main` se publica automáticamente.

## ✏️ Personalización Rápida

* **Cambiar el enlace de Telegram:** edita el atributo `href` del botón `main-btn` en `index.html`.
* **Cambiar la duración del contador:** modifica la variable `initialTime` (en segundos) en el bloque `<script>`.
* **Cambiar los textos:** edita el título (`<h1>`) y los textos con clase `subtext` en `index.html`.

*"Pronósticos con información, decisiones con estrategia."*

## 👨‍💻 Autores

**Marko Sebastián Orihuela Carrasco**
Estudiante de Ingeniería de Computación y Sistemas
MS

**Elmer Adrian Castro Ortiz**
Estudiante de Ingeniería de Computación y Sistemas
MS
