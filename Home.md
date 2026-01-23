# **Base App Traefik**

## **📌 Descripción general**

Base App Traefik es un proyecto base para levantar Traefik como proxy inverso usando Docker, pensado como punto de partida para aplicaciones modernas basadas en contenedores.

El objetivo del repositorio es ofrecer una estructura simple, reutilizable y fácil de extender para enrutar múltiples aplicaciones detrás de Traefik, sin configuraciones innecesariamente complejas.

Este proyecto es ideal para entornos de desarrollo local, pruebas y como base para arquitecturas más grandes.

### **🎯 Objetivos del proyecto**

* Proveer una base funcional de Traefik + Docker

* Simplificar el arranque y apagado del entorno

* Facilitar la integración de nuevas aplicaciones

* Servir como template para futuros proyectos

* Mantener una estructura clara y entendible

## **🧱 Estructura del proyecto**

base-app-traefik/
├── docker-compose.yml
├── traefik.yaml
├── build-run.sh
├── build-stop.sh
└── README.md

## **📂 Descripción de archivos**


### **docker-compose.yml**

Define el servicio principal de Traefik, incluyendo:

* Puertos expuestos

* Providers de Docker

* Volúmenes necesarios

* Labels para el dashboard

* Es el punto central para levantar el proxy inverso.

### **traefik.yaml**

* Archivo de configuración estática de Traefik:

* Definición de entrypoints

* Configuración del provider Docker

* Activación del dashboard

* Opciones básicas de seguridad

### **build-run.sh**

Script para:

* Construir y levantar los contenedores

* Simplificar el uso del proyecto

* Evitar recordar comandos largos de Docker

### **build-stop.sh**

Script para:

* Detener los contenedores

* Limpiar el entorno rápidamente

## **🚀 Cómo desplegar el proyecto**

### **📋 Requisitos previos**

Asegúrate de tener instalado:

* Docker

* Docker Compose

* Bash (Linux / macOS recomendado)

### **▶️ Despliegue paso a paso**

**Clona el repositorio:**

git clone https://github.com/josealzate97/base-app-traefik.git
cd base-app-traefik


Da permisos de ejecución a los scripts:

chmod +x build-run.sh build-stop.sh


**Levanta Traefik:**

./build-run.sh


**Verifica que Traefik esté corriendo:**

Dashboard (si está habilitado):
http://localhost:8080

### **⏹️ Detener el entorno**
./build-stop.sh


## **➕ Cómo agregar nuevas aplicaciones**

Este proyecto está diseñado para crecer.


**Para agregar una nueva app:**

* Define un nuevo servicio en docker-compose.yml

* Agrega los labels de Traefik al contenedor

* Asigna el dominio o path deseado

**Ejemplo conceptual:**

labels:
  - "traefik.enable=true"
  - "traefik.http.routers.app.rule=Host(`app.localhost`)"
  - "traefik.http.services.app.loadbalancer.server.port=80"

### **🧠 Casos de uso**

Base para proyectos con microservicios

Laboratorio de pruebas con Traefik

Entorno local para múltiples apps

Template para stacks Docker + Traefik

Aprender routing dinámico con Traefik

### **🛣️ Roadmap (ideas futuras)**

Soporte para HTTPS con certificados locales

Ejemplos de apps (Laravel, Node, PHP)

Variables de entorno

Separación por entornos (dev / prod)

Integración con redes externas

### **📄 Licencia**

Este proyecto se distribuye bajo la licencia definida en el repositorio.
Consulta el archivo LICENSE para más información.

### **✍️ Autor**

Jose Alzate
Proyecto base personal para experimentación y futuros desarrollos.
