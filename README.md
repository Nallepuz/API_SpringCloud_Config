# API Spring Cloud Config

Repositorio de configuración centralizada para el proyecto CozyBites.
Contiene los archivos de propiedades para los distintos entornos de la aplicación,
gestionados mediante Spring Cloud Config Server.

## Estructura
API_SpringCloud_Config/
├── apicozybites.properties          # Configuración común a todos los entornos
├── apicozybites-dev.properties      # Configuración entorno desarrollo (MySQL)
└── apicozybites-prod.properties     # Configuración entorno producción (MariaDB)

## Entornos
### Desarrollo (dev)
- Base de datos: MySQL
- BD: `bbdd_cozybites_dev`

### Producción (prod)
- Base de datos: MariaDB
- BD: `bbdd_cozybites`

## Uso
Este repositorio no se ejecuta directamente. Es consumido por el Config Server,
que lo lee y sirve la configuración a la API según el perfil activo.
