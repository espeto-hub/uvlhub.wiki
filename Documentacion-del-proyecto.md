El siguiente documento tiene como objetivo sintetizar los aspectos clave del proyecto elegido para su desarrollo, en relación con los temas abordados durante las clases. En él, se identifican claramente los miembros del equipo, el curso académico, y el nombre del proyecto, siguiendo la política de nomenclatura establecida.

# Índice
1. [Indicadores del proyecto](#1-indicadores-del-proyecto)
2. [Resumen ejecutivo](#2-resumen-ejecutivo)
3. [Descripción del sistema](#3-descripción-del-sistema)
    * [Vistazo técnico](#vistazo-tecnico)
    * [Módulos](#modulos)
    * [Estructura del proyecto](#estructura-del-proyecto)
    * [Peticiones](#peticiones)
    * [Añadidos al proyecto origen](#añadidos-al-proyecto-origen)
4. [Visión global del desarrollo](#visión-global-del-desarrollo)
    * [Fases del proceso de desarrollo](#fases-del-proceso-de-desarrollo)
    * [Ejercicio de cambio propuesto](#ejercicio-de-cambio-propuesto)
5. [Entorno de desarrollo](#entorno-de-desarrollo)
    * [Instalación local](#instalación-local)
    * [Instalación con Docker](#instalación-con-docker)
    * [Instalación con Vagrant](#instalación-con-vagrant)
6. [Ejercicio de propuesta de cambio](#ejercicio-de-propuesta-de-cambio)
    * [Planificación](#planificación)
    * [Desarrollo](#desarrollo)
    * [Pruebas](#pruebas)
    * [Pull Request](#pull-request)
    * [Despliegue](#despliegue)
    * [Mantenimiento](#mantenimiento)
7. [Conclusiones y trabajo futuro](#conclusiones-y-trabajo-futuro)
    * [Conclusiones](#conclusiones)
    * [Trabajo futuro](#trabjo-futuro)


# 1. Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | 
|----------          |-------|---------|-----|------|--------|-----------|
| Castillejo Vela, Manuel   | 45  | 37  | +1914<br>-1590   | 8  | 4 | **Rate datasets/models**<br>**Fakenodo**   |
| Domínguez Moreno, Jose Gonzalo   | 30   | 28  | +1478<br>-1201   | 11   | 4 |  **View User Profile**<br>**Advanced filtering**|
| Gálvez López, Juan Pedro    | 60   | 334  | +22830<br>-3363   | 50   | 13  | **Bot integration**|
| Pérez Lázaro, Francisco    | 47  | 59   | +2499<br>-1623   | 6  | 12 |  **Download all datasets**<br>**Advanced filtering**|
| Rodriguez Millán, Maria C.   | 46   | 34   | +957<br>-855   | 14 | 4  | **Fakenodo**<br>**Advanced filtering:**|
| **TOTAL**  |  228  |  492  |  +28890<br>-7999  |  88  | 33 |  --  |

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
![estructura](https://github.com/user-attachments/assets/b8392ac0-f5b3-4354-b24e-3fd1f9c780c1)

La organización del código fuente de este proyecto se puede dividir lógicamente en los siguientes componentes:

### Configuración del repositorio
Este apartado incluye archivos y carpetas esenciales para la configuración y documentación del proyecto:

- **.github:** dentro de esta carpeta se encuentra workflows, que alberga los archivos YAML con la configuración de GitHub Actions. Estos definen flujos de trabajo automatizados que se ejecutan en respuesta a eventos como pushes o pull requests.
- **.gitignore:** lista los archivos y directorios que Git debe excluir de su sistema de control de versiones.
- **README.md:** proporciona un resumen introductorio sobre la aplicación, útil para desarrolladores o usuarios que consulten el repositorio.
- **.pre-commit-config.yaml** proporciona la funcionalidad de formatear el código con el uso de hook Black antes de hacer commit para estandarizar el formato de los archivos.

### Archivos de aplicación
En este componente se encuentran los elementos que conforman el núcleo funcional del proyecto:

- **requirements.txt:** lista las dependencias necesarias para el proyecto en Python, que se instalan mediante pip.
- **scripts:** incluye varios scripts para automatizar tareas como la instalación de dependencias o el despliegue.
- **app:** contiene el código principal de la aplicación, incluyendo módulos que implementan las funcionalidades principales.
- **core:** alberga componentes esenciales utilizados a lo largo de la aplicación, como herramientas de utilidad y configuraciones globales.
- **migrations:** incluye los archivos necesarios para manejar las migraciones del esquema de la base de datos.

### Entorno de trabajo
Este componente reúne los elementos necesarios para configurar y gestionar el entorno del proyecto:

- **docker:** contiene archivos y configuraciones para ejecutar la aplicación en contenedores Docker, incluyendo scripts para la gestión de certificados SSL y configuraciones de NGINX.
- **vagrant:** contiene el archivo Vagrantfile y playbooks en YAML para que Ansible automatice la configuración del entorno en Vagrant.
- **.env.*:** agrupa variables de entorno requeridas para la aplicación, además de ejemplos específicos para diferentes entornos de despliegue.

### Rosemary CLI

Este apartado corresponde al desarrollo de un paquete CLI (interfaz de línea de comandos) que busca optimizar la gestión de proyectos:

- **rosemary:** contiene el código de desarrollo para el paquete Rosemary CLI, diseñado para facilitar la administración de proyectos y tareas.
- **setup.py:** define propiedades como el nombre, versión y dependencias del paquete Rosemary CLI, utilizando el estándar de distribución de paquetes de Python.

### Archivos de configuración
Finalmente, este componente incluye configuraciones relacionadas con herramientas de análisis estático:

- **.flake8:** archivo que define los parámetros para Flake8, una herramienta que verifica el cumplimiento de estándares de calidad en el código Python.
- **project.toml:** archivo para ignorar algunas incompatibilidades entre black y flake8

## 3.4 Peticiones
![uvlhubPet](https://github.com/user-attachments/assets/05a2e1fd-9dca-4eed-a69f-06e22e9692fa)
> Imagen obtenida de la pagina oficial de [UVLHUB docs](https://docs.uvlhub.io/)

## 3.5 Añadidos al proyecto origen
Aparte de los _Work Items_ realizados también se ha añadido lo siguiente:

- Se ha desarrollado un módulo completamente nuevo llamado fakenodo, cuya implementación sigue un enfoque muy similar al del módulo zenodo. Además, todas las referencias y llamadas al módulo zenodo desde el módulo datasets han sido sustituidas por equivalentes que apuntan al nuevo módulo fakenodo.

- Workflows: 
     - **Codacy:** Este flujo de trabajo de GitHub Actions, denominado "Codacy Coverage", se ejecuta cuando se realiza un push al repositorio. Configura un entorno de pruebas en Ubuntu con MySQL como servicio, y realiza varias acciones, como verificar dependencias desactualizadas, configurar Python 3.12, instalar las dependencias del proyecto y realizar una auditoría de seguridad con pip-audit. Luego, ejecuta pruebas con pytest, genera un informe de cobertura de código y lo envía a Codacy para su análisis, utilizando un token de proyecto almacenado en los secretos del repositorio.
     - **Conventional commits:** Este flujo de trabajo de GitHub Actions, llamado "Commits Syntax Checker", se ejecuta en eventos relacionados con los pull requests hacia la rama main (como apertura, reabierto, editado, solicitud de revisión o sincronización) y en pushes a dicha rama. Su propósito es verificar que los mensajes de los commits sigan el formato de Conventional Commits. Utiliza un entorno Ubuntu y consta de dos pasos: primero, realiza el checkout del código y luego ejecuta la acción webiny/action-conventional-commits para validar la sintaxis de los mensajes de los commits.
     - **Create and publish a Docker image:** Este flujo de trabajo de GitHub Actions, denominado "Create and publish a Docker image", se ejecuta de forma manual a través de workflow_dispatch o automáticamente cuando el flujo de trabajo "Create release on merge PR" se completa. Su objetivo es construir y publicar una imagen Docker en el GitHub Container Registry. Primero, realiza el checkout del repositorio y obtiene la última etiqueta de versión. Luego, inicia sesión en el registro de contenedores de GitHub, construye la imagen Docker con el tag correspondiente y la sube al registro. Finalmente, también etiqueta la imagen como latest y la publica en el mismo registro.
     - **Lint:** Este flujo de trabajo de GitHub Actions, llamado "Python Lint", se ejecuta tanto en eventos de pull request como manualmente a través de workflow_dispatch. Su propósito es realizar un análisis estático del código Python utilizando flake8. Primero, configura un entorno de Python con la versión especificada (3.x), luego instala las dependencias necesarias, como flake8, y finalmente ejecuta el linter sobre los directorios app, core y rosemary para verificar el cumplimiento de las reglas de estilo y calidad del código.
     - **PR Check:** Este flujo de trabajo de GitHub Actions, llamado "Check PR attributes", se ejecuta cuando un pull request hacia la rama main es abierto, editado, sincronizado, etiquetado, asignado o tiene cambios en los hitos. Su objetivo es verificar que el pull request cumpla con ciertos requisitos: debe tener una etiqueta válida (WI o incidencia), debe estar asignado a alguien y debe tener un hito asignado. Si alguna de estas condiciones no se cumple o si hay etiquetas incorrectas, se marca el error y se envía un comentario al pull request con el estado de cada validación. Si se encuentran problemas, el flujo termina con un error.
     - **Create release on merge PR:** Este flujo de trabajo de GitHub Actions, denominado "Create release on merge PR", se ejecuta cuando un pull request hacia la rama main se cierra, pero solo si el pull request ha sido fusionado. Su objetivo es crear una nueva versión de lanzamiento (release) automáticamente al fusionar el pull request. Utiliza la etiqueta del pull request para determinar el tipo de incremento de versión: si la etiqueta incluye WI, se considera un incremento de versión menor, y si no, se usa un incremento de versión de tipo "patch". El flujo utiliza un token de GitHub para crear el release con la acción release-on-merge-action.
     - **Run Selenium tests:** Este flujo de trabajo de GitHub Actions, llamado "Run Selenium tests", se ejecuta en eventos de push y pull request y tiene como objetivo configurar un entorno de pruebas para ejecutar pruebas de Selenium en un sistema Ubuntu. Configura un contenedor de MySQL, establece las variables de entorno necesarias, realiza el checkout del código, instala las dependencias y configura el Chromedriver para las pruebas. Luego, ejecuta migraciones de base de datos, siembra datos de prueba y arranca el servidor Flask en segundo plano. Finalmente, corre las pruebas de Selenium para validar el funcionamiento de la aplicación.
     - **Run tests:** Este flujo de trabajo de GitHub Actions, denominado "Run tests", se ejecuta en eventos de push o pull request a las ramas main y develop, y tiene como objetivo ejecutar pruebas automatizadas usando pytest. Configura un entorno de pruebas en Ubuntu, levantando un contenedor MySQL con los parámetros necesarios para la base de datos. Luego, realiza el checkout del código, configura Python 3.12 e instala las dependencias del proyecto. Después, ejecuta las pruebas de pytest sobre el código, ignorando aquellas que estén relacionadas con selenium, utilizando un entorno de base de datos MySQL configurado específicamente para las pruebas.
     - **Dependabot:** Este archivo de configuración de Dependabot está configurado para realizar actualizaciones automáticas de versiones de dependencias en un proyecto de Python que utiliza pip. En la sección updates, se indica que el ecosistema de paquetes es pip y que los manifiestos de paquetes (como requirements.txt) se encuentran en el directorio raíz (/). Además, se establece que las actualizaciones se verificarán a diario (interval: "daily"), lo que garantiza que las dependencias se mantengan actualizadas de manera regular.

# 4. Visión global del desarrollo
En el ámbito del desarrollo de software, es crucial seguir un enfoque estructurado y bien establecido que facilite la evolución del producto de manera controlada, asegurando tanto la calidad como la satisfacción del cliente. Este enfoque cubre todas las etapas, desde la planificación inicial hasta la implementación de cambios en producción, incluyendo el desarrollo, las pruebas y la gestión de la configuración. Durante todo el ciclo de vida del proyecto, se emplean distintas herramientas que apoyan la gestión del código, integración continua(CI) y despliegue continuo(CD)

## 4.1 Fases del proceso de desarrollo
### Planificación
La planificación juega un papel fundamental en este proceso, ya que define el alcance y los requisitos de cada Work Item (WI). Los WI se dividen en tareas concretas y se organizan según la prioridad establecida en el acta fundacional del proyecto. Cada tarea se asigna a un miembro del equipo y se registra como un issue en GitHub.
 - **Herramientas:** GitHub Project

### Desarrollo:
Cada miembro se ocupa de su Issue. Se crean las issues correspondientes y sus respectivas ramas de desarrollo, según lo estipulado en el acta fundacional. El progreso de cada tarea se actualiza mediante GitHub Projects Ej:(uso de closses #nºissue). Se promueve el uso de Conventional Commits y atómicos, así como la creación de pull requests (PR) para integrar los cambios a main después de ser aprobados todas las GitHub Actions, cumpliendo con las directrices establecidas en el acta fundacional. 
 - **Herramientas: ** GitHub Project, GitHub Actions.

### Testing:
Cada miembro del equipo será responsable de implementar las pruebas necesarias para validar el código o la funcionalidad que se le ha asignado, asegurando que se cumplan los requisitos y estándares del proyecto. Estas pruebas abarcarán distintos tipos, como las pruebas unitarias, que verifican el correcto funcionamiento de las unidades individuales de código; las pruebas de Selenium, orientadas a validar el comportamiento de la interfaz de usuario en diferentes navegadores; y las pruebas de rendimiento con Locust, para evaluar la capacidad de la aplicación frente a cargas de tráfico. Una vez que los tests estén escritos, se automatizarán mediante las GitHub Actions previamente configuradas, garantizando que las pruebas se ejecuten de forma continua y en cada actualización del código. Este proceso asegura que cualquier cambio realizado en el código pase por un ciclo de validación riguroso, lo que minimiza errores y asegura que todo esté en perfecto estado antes de integrar las modificaciones en la rama principal (main).
 - **Herramientas:** Selenium (testing de interfaz), Locust (testing de carga).

### Despliegue:
 Cuando se realiza una fusión en una pull request hacia la rama principal (main), nuestro sistema, mediante las acciones configuradas, genera automáticamente una nueva release. Esta release desencadena una acción adicional para crear la imagen de Docker correspondiente al código actualizado de la rama main.

En el servidor de producción, existe un contenedor que monitorea constantemente la existencia de actualizaciones en dicha imagen. En caso de detectar una nueva versión, el contenedor apaga temporalmente el servicio en ejecución, lo reemplaza con el nuevo contenedor y procede a reiniciarlo, garantizando la continuidad del servicio con la última versión disponible.

El uso de Tailscale automatiza la configuración de la red, utilizando autenticación basada en identidades como Google, Microsoft, GitHub, entre otros. Esto permite gestionar el acceso y las conexiones de manera eficiente y segura. 
 
 - **Herramientas:** Servidor privado, Tailscale, GitHub Actions.  


## 4.2 Ejercicio de cambio propuesto
**Ejercicio propuesto:** Quitar el texto _Opciones_ de la barra de navegación superior, ya que no está haciendo su función y no la necesitamos.

### Estructura del cambio:
- **Crear issue:** En GitHub Projects, se crea una issue utilizando la plantilla correspondiente según el tipo de tarea. En nuestro repositorio, disponemos de tres plantillas: una para Work Items (WI), otra para Incidencias y una última para blank issues (issues en blanco). Es fundamental que al crear la issue, se explique de la manera más detallada posible la tarea que se va a realizar, incluyendo los objetivos, pasos a seguir y cualquier contexto relevante para su correcta ejecución. Esto facilita la comprensión y el seguimiento de la tarea por parte de los miembros del equipo.

- **Configurar la issue: ** Se debe asignar la issue a un miembro del equipo de desarrollo, asegurándose de que la persona responsable de la tarea esté claramente indicada. Además, es necesario agregar los labels correspondientes, conforme a lo establecido en el Acta de Constitución, para categorizar y priorizar la tarea adecuadamente. También se debe vincular la issue a un proyecto dentro de GitHub Projects para un mejor seguimiento del progreso. Finalmente, se debe seleccionar el Milestone que esté asociado a la tarea, para establecer su relación con el ciclo de desarrollo y las fechas de entrega.

- **Desarrollo:** Mover la tarea a _In Progress_ dentro del tablero Projects, Crear la rama desde la Issue, moverse al entorno local, realizar el desarrollo del cambio, Realizar el pre-commit/commit correspondiente y crear la Pull Request.

- **Actualizar la _Pull Request_:** Añadir en la PR Asignee, Reviewer, labels, milestone y comentario _Closses #nºIssue_ para cerrar automáticamente la tarea.

- **Aprobar _Pull Request_:** Clonar la rama en local, ver que todo funciona correctamente, Empezar la review de los ficheros viendo todos cambios, (Aprobar/rechazar/Comentar) En caso de aprobar los cambios se realiza el merge. Se comprueba que la Release incrementa según lo esperado y comprobar la versión de _Producción_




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
## 6.6 Mantenimiento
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







