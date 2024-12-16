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
| Castillejo Vela, Manuel   | Cell 2   | 37  | +1914<br>-1590   | Cell 3   | Cell 3   | **Rate datasets/models**<br>**Fakenodo**   |
| Domínguez Moreno, Jose Gonzalo   | Cell 5   | 10  | +690<br>-568   | Cell 6   | Cell 6   |  **View User Profile**<br>**Advanced filtering**|
| Gálvez López, Juan Pedro    | Cell 8   | 328  | +22830<br>-3363   | Cell 9   | Cell 9   | **Bot integration**|
| Pérez Lázaro, Francisco    | 45  | 58   | +2272<br>-1395   | 6  | 15 |  **Download all datasets**<br>**Advanced filtering**|
| Rodriguez Millán, Maria C.   | Cell 8   | 29   | +897<br>-483   | Cell 9   | Cell 9   | **Fakenodo**<br>**Advanced filtering:**|
| **TOTAL**  |    |    |    |    |   |    |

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



# 5. Entorno de desarrollo


#### Descripción general del entorno usado
- **Flask:** un microframework escrito en Python que permite desarrollar aplicaciones web de manera rápida y eficiente. Altamente extensible y adecuado tanto para aplicaciones sencillas como para proyectos de gran escala. 

- **Docker:** plataforma de virtualización ligera que permite empaquetar aplicaciones y sus dependencias en contenedores portátiles. Esto asegura que la aplicación se ejecute de manera consistente, sin importar el entorno de despliegue.
    


- **Mariadb:** base de datos relacional de código abierto, derivada de MySQL, conocida por su robustez, rendimiento y compatibilidad con múltiples entornos de desarrollo y producción. Es una opción ideal para aplicaciones que requieren alta disponibilidad y escalabilidad.

## 5.1 Instalación local

### Clona el repositorio
```bash
git clone <url-del-repositorio>
cd <directorio-del-repositorio>
```

Tras clonar el repositorio deberá seguir los pasos de instalación dentro de la documentación oficial de [uvlhub](https://docs.uvlhub.io/installation/manual_installation).


## Instala las dependencias necesarias
pip install -r requirements.txt

## 5.2 Instalación con Docker
```bash
<a name="instalación-con-docker"></a>
```


### Clona el repositorio
git clone <url-del-repositorio>
cd <directorio-del-repositorio>

### Levanta los contenedores necesarios
docker-compose up

### Accede al entorno configurado desde http://localhost
5.3 Instalación con Vagrant
<a name="instalación-con-vagrant"></a>

bash
Copy code
### Instala Vagrant y VirtualBox
sudo apt update
sudo apt install vagrant virtualbox

### Clona el repositorio
git clone <url-del-repositorio>
cd <directorio-del-repositorio>/vagrant

# Levanta la máquina virtual con Vagrant
vagrant up

Accede al entorno desde http://localhost


## 6. Ejercicio de propuesta de cambio
<a name="ejercicio-de-propuesta-de-cambio"></a>

## 6.1 Planificación
<a name="planificación"></a>


#### Crear una rama para implementar el cambio
git checkout -b feature/notificaciones
## 6.2 Desarrollo
<a name="desarrollo"></a>


### Actualiza el modelo de datos
### Añade una tabla 'notifications' con los campos: usuario, mensaje y timestamp

### Modifica el controlador
### Implementa la lógica para crear y enviar notificaciones

### Actualiza las vistas
### Incluye una sección para visualizar notificaciones de los usuarios
## 6.3 Pruebas
<a name="pruebas"></a>


### Ejecuta pruebas funcionales
rosemary selenium

### Ejecuta pruebas de carga
rosemary locust

### Ejecuta pruebas unitarias
rosemary test
## 6.4 Pull Request
<a name="pull-request"></a>


#### Crea un Pull Request para revisión de código
git add .
git commit -m "Implementación de notificaciones para usuarios"
git push origin feature/notificaciones
## 6.5 Despliegue
<a name="despliegue"></a>



### Fusionar y desplegar los cambios
git checkout main
git merge feature/notificaciones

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

Mejorar el diseño de la sección de notificaciones.
Implementar más tipos de notificaciones basadas en eventos adicionales.
Optimizar el rendimiento para manejar un gran número de usuarios concurrentes.







