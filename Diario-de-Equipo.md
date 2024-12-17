# espeto-hub - Diario del equipo

## Miembros del grupo (en orden alfabético según apellido):
- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

## Resumen de total de reuniones empleadas en el equipo
- Total de reuniones: 6
- Total de reuniones presenciales: 4
- Total de reuniones virtuales: 2
- Total de tiempo empleado en reuniones presenciales: 6h 30m
- Total de tiempo empleado en reuniones virtuales: 3h 15m

## Actas de reunión

### 2024-11-05

#### Asistentes

- Castillejo Vela, Manuel
- Gálvez López, Juan Pedro
- Pérez Lázaro, Fancisco

#### Acuerdos tomados

- Selección de último WI
- Creación de issues
- Asignación de issues a miembros del equipo

--- 
### 2024-11-19

#### Asistentes

- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

#### Acuerdos tomados

- Manu -> Rate datasets
- Francisco -> Documentación y fix test
- Gonzalo -> User profile tests
- Juan Pedro -> Codacy y empezar bot integration
- María -> Tests Selenium fakenodo

--- 
### 2024-11-28

#### Asistentes

- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

#### Acuerdos tomados

- Mejorar el acta fundacional
- Usar nomenclaturas revisadas y consistentes para commits, ramas, issues y PRs a partir de ahora
- Por recomendación del profesor, no modificar aquellos commits, ramas, issues o PRs ya creados

--- 
### 2024-12-4

#### Asistentes

- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

#### Acuerdos tomados
- Establecer estructura y diseño de tests en el Acta fundacional > Francisco
- Usar _test:_ en los mensajes de commits relacionados con tests
- Hacer más test de carga en general
- Empezar bot integration > Juan Pedro
- Empezar advanced filtering > María

--- 
### 2024-12-11 (seguimiento CI y CD)

#### Asistentes

- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

#### Acuerdos tomados

- Diseño de releases > Juan Pedro
- Bot > Juan Pedro
- Test rate datasets > Manu
- Investigar Fakenodo > María
- Tests de advanced filtering > Gonzalo
- Documentación > Francisco
- Recuperar notas de reunión perdidas > Francisco
- Despliegue en Vagrant > quien pueda
- Cambiar linter por formatter > Francisco
- Pre-hook de Conventional Commits > Francisco
- Testing de Locust automatizado > quien quiera

- Tener los WI para el viernes 13
- Nuevo esquema de versionado:
  - Semantic versioning en formato `vX.Y.Z` donde:
    - `X` es el número de versión mayor, que se incrementa al comenzar una milestone.
    - `Y` es el número de versión menor, que se incrementa al añadir un WI.
    - `Z` es el número de versión de parche, que se incrementa al corregir una incidencia.

### 2024-12-17

#### Asistentes

- Castillejo Vela, Manuel
- Domínguez Moreno, Jose Gonzalo
- Gálvez López, Juan Pedro
- Pérez Lázaro, Francisco
- Rodriguez Millán, Maria C.

#### Acuerdos tomados

- Terminar las issues restantes > todos
- Estructura de la presentación:
    1. Crear issue (Gonzo)

      - Enseñar error
      - Crear issue

    2. Limpiar la issue (Manu)

      - Poner asignee
      - Labels
      - Proyecto
      - Milestone

    3. Desarrollo (Juan Pedro)

      - Mover a in progress
      - Hacer la rama
      - Meterme en local
      - Hacer el cambio
      - Commit
      - Hacer PR

    4. Limpiar PR (Paco)

      - Añadir asignee
      - Añadir reviewer
      - Añadir labels: incidencia, media
      - Añadir milestone
      - Comentario de 'Closes #nn'

    5. Aprobar la PR (María)

      - Clonar la rama
      - Ver que funciona en local
      - Start a review
      - Approve
      - Merge
      - Enseñar Actions de release, image
      - Enseñar nueva versión en producción