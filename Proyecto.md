# Proyecto

El sistema está desarrollado en **Java**, con arquitectura modular.  
El flujo de trabajo en GitHub sigue el modelo **Git Flow** con los siguientes branches:

- `master`: contiene la versión final estable, marcada con tags de release (ejemplo: `v1.0`).
- `develop`: integra todas las funcionalidades desarrolladas antes de pasarlas a producción.
- `feature/*`: cada funcionalidad se desarrolla en un branch independiente, como:
  - `feature/alta-doctor`
  - `feature/alta-paciente`
  - `feature/listar-citas`
  - `feature/crear-cita`

### Dependencias
- Java 17+  
- IntelliJ IDEA (o cualquier IDE con soporte para Maven/Gradle o configuración manual).  

### Ejecución
El proyecto genera un **FAT JAR** que incluye todas las dependencias.  
Para ejecutar la aplicación:
```bash
java -jar Evidencia1.jar
