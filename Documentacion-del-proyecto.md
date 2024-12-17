# DOCUMENTO DEL PROYECTO
# espeto-hub
El siguiente documento tiene como objetivo sintetizar los aspectos clave del proyecto elegido para su desarrollo, en relación con los temas abordados durante las clases. En él, se identifican claramente los miembros del equipo, el curso académico, y el nombre del proyecto, siguiendo la política de nomenclatura establecida.

# Índice
1. [Indicadores del proyecto](#1-indicadores-del-proyecto)
2. [Resumen ejecutivo](#2-resumen-ejecutivo)
3. [Descripción del sistema](#3-descripción-del-sistema)
    1. [Vistazo técnico](#vistazo-tecnico)
    2. [Módulos](#modulos)
    3. [Estructura del proyecto](#estructura-del-proyecto)
    4. [Peticiones](#peticiones)
    5. [Añadidos al proyecto origen](#añadidos-al-proyecto-origen)
4. [Visión global del desarrollo](#visión-global-del-desarrollo)
    1. [Introducción](#introduccion)
    2. [Fases del proceso de desarrollo](#fases-del-proceso-de-desarrollo)
    3. [Ejercicio de cambio propuesto](#ejercicio-de-cambio-propuesto)
5. [Entorno de desarrollo](#entorno-de-desarrollo)
    1. [Instalación local](#instalación-local)
    2. [Instalación con Docker](#instalación-con-docker)
    3. [Instalación con Vagrant](#instalación-con-vagrant)
6. [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio)
    1. [Planificación](#planificación)
    2. [Desarrollo](#desarrollo)
    3. [Pruebas](#pruebas)
    4. [Pull Request](#pull-request)
    5. [Despliegue](#despliegue)
    6. [Mantenimiento](#mantenimiento)
7. [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro)
    1. [Conclusiones](#conclusiones)
    2. [Trabajo futuro](#trabjo-futuro)


# 1. Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | 
|----------          |-------|---------|-----|------|--------|-----------|
| Castillejo Vela, Manuel   | 45  | 37  | +1914<br>-1590   | 8  | 4 | **Rate datasets/models**<br>**Fakenodo**   |
| Domínguez Moreno, Jose Gonzalo   | Cell 5   | 10  | +690<br>-568   | 10   | 4 |  **View User Profile**<br>**Advanced filtering**|
| Gálvez López, Juan Pedro    | 60   | 328  | +22830<br>-3363   | 50   | 13  | **Bot integration**|
| Pérez Lázaro, Francisco    | 45  | 58   | +2272<br>-1395   | 6  | 12 |  **Download all datasets**<br>**Advanced filtering**|
| Rodriguez Millán, Maria C.   | Cell 8   | 29   | +897<br>-483   | Cell 9   | 3   | **Fakenodo**<br>**Advanced filtering:**|
| **TOTAL**  |    |    |    |    | 33 |  --  |

> Se generaron numerosos commits debido a los inconvenientes que enfrentaron los integrantes del grupo al ejecutar Selenium de manera local. Como solución, las pruebas de Selenium se realizaron a través de GitHub Actions.

Fuentes para obtener las métricas del proyecto:
- **Horas dedicadas:**
    - Ya que GitHub no computa directamente las horas realizadas por cada equipo, cada persona tiene una estimación de las horas dedicadas al proyecto.

- **Commits:** 
    - Antes de comenzar el proyecto se eliminaron todos los commits, para obtener un historial fiable de commits realizados por los miembros del grupo.
        - [Historial de commits](https://github.com/espeto-hub/uvlhub/graphs/contributors)
    
- **Líneas de Código(LoC):** 
    - Para el recuento de líneas de código por desarrollador usamos _Insights_ de GitHub.
        - [Líneas de código](https://github.com/espeto-hub/uvlhub/graphs/contributors)

- **Test:**
    - Los integrantes del equipo han llevado a cabo las pruebas correspondientes a sus Work Items. Estas pruebas pueden identificarse mediante el uso del prefijo "test:" en los mensajes de los commits. También pueden encontrarse en el [GitHub Actions](https://github.com/espeto-hub/uvlhub/actions) todos los tests automatizados.

- **Issues:**
    - Gracias a los tableros Projects de GitHub, es posible visualizar todas las _Issues_ de una manera más clara y organizada: [Issues](https://github.com/orgs/espeto-hub/projects/3)

- **Work Items:** Los miembros del equipo han organizado las tareas durante las reuniones realizadas, con el objetivo de dividir el trabajo de manera equitativa y óptima. Las Issues se asocian a los Work Items y pueden visualizarse en: [Issues](https://github.com/orgs/espeto-hub/projects/3)



# 2. Resumen Ejecutivo
Este proyecto, desarrollado como parte del curso universitario EGC por el equipo espeto-Hub, busca mejorar el proyecto UVLHub mediante la implementación de nuevas funcionalidades y la adopción de los principios de integración continua (CI) y despliegue continuo (CD). Se ha puesto un fuerte énfasis en la evolución y la gestión del código para garantizar su calidad y sostenibilidad.

El grupo espeto-hub ha desarrollado las siguientes funcionalidades:

**DIFICULTAD** [ H=HARD, M=MEDIUM, L=LOW ]
- **(H) Fakenodo:** representación simplificada de Zenodo. Este componente permitirá emular su funcionalidad sin necesidad de depender de un servicio externo real. 

- **(H) Advanced filtering:** Como usuario quiero filtrar por número de features, número de productos, etc.., para obtener conjuntos de datos según mis necesidades.

- **(H) Bot integration(Discord)** Como usuario quiero poder utilizar un bot en Discord para realizar distintas funciones sobre uvlhub sin tener que acceder a la página web.

- **(M) Download All Datasets** Como usuario quiero tener un botón que me permita descargar todos los datasets con todos sus modelos en todos los formatos.

- **(M) Rate datasets/models** Como usuario, quiero poder calificar los conjuntos de datos y/o modelos de características en el repositorio.

- **(L) View user profile** Como usuario, quiero poder hacer click en el perfil de un usuario para ver sus datasets subidos.

# 3. Descripción del sistema
## 3.1 Vistazo técnico
UVLHub es una plataforma web diseñada para gestionar modelos en formato UVL (Universal Variability Language). La aplicación, construida con el framework Flask, permite a los usuarios acceder desde un navegador y ofrece una serie de funcionalidades clave, integrando distintos servicios para facilitar el almacenamiento, análisis y distribución de los modelos de características.

![uvlhub1](https://github.com/user-attachments/assets/b1e609c5-6963-447a-a814-723f49cdff52)
> Imagen obtenida de la pagina oficial de [UVLHUB docs](https://docs.uvlhub.io/)


- **Aplicación web**

UVLHub es una aplicación web desarrollada utilizando el framework Flask, cuyo acceso principal se realiza a través de un navegador. Además, esta plataforma combina cuatro servicios distintos: almacenamiento local para guardar modelos UVL e información relacionada, integración con Zenodo para la persistencia de datos, análisis automático de modelos de características (AAFM) mediante la herramienta Flamapy, y un servicio RESTful que permite ampliar sus funcionalidades a través de una API hacia otros dominios.

- **Almacenamiento local**

Los usuarios pueden cargar modelos en formato UVL en la aplicación. Los archivos subidos se almacenan localmente, mientras que los metadatos, como el título, descripción y autores, se registran en una base de datos relacional.

- **Zenodo**

Zenodo es un repositorio de acceso abierto que facilita a investigadores y académicos compartir y conservar datos, publicaciones, software y otros resultados científicos.

Aunque los archivos se almacenan de manera local, también se cargan en el repositorio general de Zenodo como una medida adicional de seguridad. Esto asegura que, incluso si UVLHub estuviera fuera de servicio, los datos puedan recuperarse sin pérdidas directamente desde Zenodo.

- **AAFM con Flamapy**

UVLHub permite a los usuarios realizar análisis automáticos de sus modelos UVL para verificar su estructura. Este análisis, realizado mediante Flamapy, ofrece funcionalidades como comprobar la validez del modelo, contar las características o determinar el número de productos distintos que pueden derivarse del mismo.

- **API Rest**

UVLHub proporciona una API REST de acceso gratuito para los usuarios registrados como desarrolladores. Esta API facilita la integración de modelos validados de la plataforma en otros dominios externos.

## 3.2 Módulos
![modulos](https://github.com/user-attachments/assets/c8cf02bf-b458-4627-91b8-d7642530510a)
> Imagen obtenida de la pagina oficial de [UVLHUB docs](https://docs.uvlhub.io/)

## 3.3 Estructura del proyecto
![estructura](https://github.com/user-attachments/assets/1e9413de-6e34-4d2f-95c4-dffdfe62dec6)


## 3.4 Peticiones
![uvlhubPet](https://github.com/user-attachments/assets/05a2e1fd-9dca-4eed-a69f-06e22e9692fa)
> Imagen obtenida de la pagina oficial de [UVLHUB docs](https://docs.uvlhub.io/)

## 3.5 Añadidos al proyecto origen

# 4. Visión global del desarrollo
## 4.1 Introducción
## 4.2 Fases del proceso de desarrollo
## 4.3 Ejercicio de cambio propuesto

# 5. Entorno de desarrollo
<a name="entorno-de-desarrollo"></a>

#### Descripción general del entorno usado
- **Flask:** un microframework escrito en Python que permite desarrollar aplicaciones web de manera rápida y eficiente. Altamente extensible y adecuado tanto para aplicaciones sencillas como para proyectos de gran escala. 

- **Docker:** plataforma de virtualización ligera que permite empaquetar aplicaciones y sus dependencias en contenedores portátiles. Esto asegura que la aplicación se ejecute de manera consistente, sin importar el entorno de despliegue.
    
- **Mariadb:** base de datos relacional de código abierto, derivada de MySQL, conocida por su robustez, rendimiento y compatibilidad con múltiples entornos de desarrollo y producción. Es una opción ideal para aplicaciones que requieren alta disponibilidad y escalabilidad.


## Clona el repositorio
```bash
git clone <url-del-repositorio>
cd <directorio-del-repositorio>
```

## Instala las dependencias necesarias
```bash
pip install -r requirements.txt
```

## 5.1 Instalación local
<a name="instalación-local"></a>

Tras clonar el repositorio e instalar las dependencias deberá seguir los pasos de instalación dentro de la documentación oficial de [uvlhub](https://docs.uvlhub.io/installation/manual_installation).



## 5.2 Instalación con Docker
<a name="instalación-con-docker"></a>

Tras clonar el repositorio e instalar las dependencias deberá seguir los pasos de instalación dentro de la documentación oficial de [uvlhub](https://docs.uvlhub.io/installation/installation_with_docker).


## 5.3 Instalación con Vagrant
<a name="instalación-con-vagrant"></a>

Tras clonar el repositorio e instalar las dependencias deberá seguir los pasos de instalación dentro de la documentación oficial de [uvlhub](https://docs.uvlhub.io/installation/installation_with_vagrant).



## 6. Ejercicio de propuesta de cambio
<a name="ejercicio-de-propuesta-de-cambio"></a>

## 6.1 Planificación
<a name="planificación"></a>

#### Reunión de equipo
El equipo de trabajo se reunió para planificar la ejecución del cambio, en la reunión se especificó el error (se encontró un apartado del navbar que no era necesario), que rol cumpliría
cada miembro del equipo, y el orden de la ejecución de las tareas.
## 6.2 Desarrollo
<a name="desarrollo"></a>

Un miembro del equipo crearía y definiría la issue relacionada. Una vez dentro de la issue se le asignará a un miembro del equipo que se dedicará a ella. Una vez empiece a trabajar en 
la issue la moverá en el panel de trabajo al apartado de ejecución y cuando haya efectuado los cambios necesarios y funcione localmente se pasará a la etapa de revisión.


## 6.3 Pruebas
<a name="pruebas"></a>
En este caso al ser algo simple que no tiene distintas posibilidades de ejecución no se efectuaron tests para ello.
## 6.4 Pull Request
<a name="pull-request"></a>


#### Crea un Pull Request para revisión de código
Se creará una pull request relacionada con la issue definida y se asignará a un reviewer para que compruebe el workflow y que todo está en orden.
## 6.5 Despliegue
<a name="despliegue"></a>

Una vez los cambios efectuados se hayan mergeado con main cada miembro del equipo deberá desplegar la nueva versión en su equipo. Además automaticamente una release con los cambios efectuados se habrá creado.


### Desplegar los cambios
```bash
git checkout main

```

 Desplegar en el servidor de producción (según la configuración del proyecto)
##6.6 Mantenimiento
<a name="mantenimiento"></a>


 Monitorear el sistema para garantizar que las notificaciones funcionan correctamente
 Actualizar la documentación en caso de futuros cambios
# 7. Conclusiones y trabajo futuro
<a name="conclusiones-y-trabajo-futuro"></a>

## 7.1 Conclusiones
<a name="conclusiones"></a>


 El uso de herramientas como Docker y workflows automatizados mejoró la eficiencia del desarrollo.
 La planificación adecuada permitió una implementación rápida y sin errores mayores.

## 7.2 Trabajo futuro
<a name="trabajo-futuro"></a>

Mejorar el diseño actual.
Implementar más tipos de notificaciones relacionadas con el uso de bots.
Implementar filtros relacionados con las calificaciones.







