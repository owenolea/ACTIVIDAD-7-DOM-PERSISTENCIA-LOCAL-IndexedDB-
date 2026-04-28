# ACTIVIDAD 7: DOM & PERSISTENCIA LOCAL (IndexedDB) - PWD 7° 2° Grupo B
EEST N°1 "Eduardo Ader" - 7° 2º Año - Prof. York

## 📅 Descripción del Proyecto

Sistema web de reporte de reclamos y trámites desarrollado con tecnologías web modernas (HTML5, CSS3, JavaScript). La aplicación permite a los ciudadanos registrar problemas en su comunidad con geolocalización integrada, gestión de imágenes y descripción detallada de incidentes.

En esta evolución del proyecto OTR (Observatorio de Trámites y Reclamos) se incorpora persistencia local mediante IndexedDB, permitiendo que los datos ingresados por el usuario se guarden automáticamente en el navegador. De esta manera, el sistema evita la pérdida de información ante recargas, cierres del navegador o falta de conexión a internet, mejorando la experiencia de usuario y acercando la aplicación a un comportamiento de software real.

**OTR (Observatorio de Trámites y Reclamos)** resuelve la necesidad de un sistema ágil y accesible para que los ciudadanos reporten problemas públicos como infraestructura dañada, basura, pozos, árboles caídos, entre otros, con la capacidad de asignar niveles de urgencia y ubicación geográfica precisa.


## 👥 Equipo de Desarrollo
Owen Olea

## 🛠️ Stack Tecnológico
Lenguajes: HTML5, CSS3, JavaScript (ES6+)
Librerías: Leaflet.js (mapas), Toastify-js (notificaciones)
Almacenamiento: IndexedDB (persistencia local en navegador)
Geolocalización: OpenStreetMap (Nominatim)
Entorno: Visual Studio Code
Control de Versiones: Git / GitHub

## 🏗️ Arquitectura del Sistema
Este proyecto sigue una arquitectura frontend enriquecida con persistencia local:

Capa de Presentación: HTML5 semántico, CSS3 con diseño responsivo y estilos modernos.
Capa de Interacción: JavaScript para manejo del DOM, eventos y lógica de negocio.
Capa de Mapas: Leaflet.js integrado para captura de ubicaciones geográficas.
Capa de Validación: Validación en cliente con feedback visual mediante Toastify.
Capa de Persistencia Local: Implementación de IndexedDB para almacenamiento automático de datos del formulario, permitiendo recuperación de información al recargar la aplicación sin depender de un servidor externo.

## 📁 Estructura del Repositorio
otr/
├── index.html # Interfaz principal del formulario
├── script.js # Lógica JS + IndexedDB + validaciones
├── style.css # Estilos visuales
├── LICENSE # Licencia MIT
├── README.md # Documentación del proyecto
└── .gitignore # Archivos ignorados

## 🚀 Instalación y Ejecución
Clonar repositorio:

git clone https://github.com/usuario/otr.git

Abrir en navegador:

Navegar a la carpeta del proyecto
Abrir index.html en cualquier navegador moderno

No requiere servidor ni conexión a internet para su funcionamiento básico, ya que utiliza almacenamiento local.
## 📄 Licencia
Este proyecto se distribuye bajo la licencia MIT.
