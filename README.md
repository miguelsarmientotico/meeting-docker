# Meeting UNSA

Despliegue de la aplicacion de Meeting UNSA


![Logo](https://cdn.kibrispdr.org/data/119/download-logo-unsa-14.png)

## Estructura del proyecto

* meeting-project
  * meeting
  * meeting-api
  * dock
    * start.sh
    * start.bat
    * stop.sh
    * stop.bat

## Desplegar Localmente

Clone el frontend

```bash
  git clone https://gitlab.com/meetingunsa/meeting.git
```

Clone el backend

```bash
  git clone https://gitlab.com/meetingunsa/meeting-api.git
```
Clone el dock 

```bash
  git clone https://gitlab.com/meetingunsa/dock.git
```


## Deployment

Despliegue el proyecto

```bash
  cd dock
  ./start.sh
```


## Puertos

Despliegue el proyecto

* backend:meeting-api
  * port:8080
* frontend:meeting
  * port:4200
* postgres: 
  * port:5004
* mongo: 
  * port:27017
* keycloak:
  * port:8081
  * port:8443