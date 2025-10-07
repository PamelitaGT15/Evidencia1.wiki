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
```

---

### 3. **Guías**
Aquí pones tutoriales rápidos: cómo instalar, usar y contribuir.

Ejemplo:
```md
```
# Guías

## Instalación
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/usuario/Evidencia1.git
```
2. Abrir el proyecto en IntelliJ IDEA.

3. Asegurarse de que existe la carpeta db/ (se crea automáticamente si no está).
