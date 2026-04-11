# Gradle

## ¿Qué es Gradle?

Gradle es una herramienta de **automatización de construcción** (build automation) de código abierto, diseñada para ser lo suficientemente flexible como para construir casi cualquier tipo de software. Es el sistema de build oficial para Android y una opción popular para proyectos Java, Kotlin, Groovy, Scala y más.

## Características principales

- **Rendimiento alto**: Gradle usa caché de construcción incremental, lo que evita re-ejecutar tareas cuyas entradas y salidas no han cambiado.
- **Lenguaje de scripting flexible**: Los scripts de construcción se pueden escribir en **Groovy DSL** o **Kotlin DSL**.
- **Gestión de dependencias**: Gradle resuelve dependencias desde repositorios como Maven Central o JCenter.
- **Multi-proyecto**: Soporta proyectos con múltiples módulos (multi-project builds).
- **Extensible**: Permite crear tareas y plugins personalizados.

## Estructura básica de un proyecto Gradle

```
mi-proyecto/
├── build.gradle          # Script principal de construcción (Groovy DSL)
├── settings.gradle       # Configuración del proyecto
├── gradlew               # Gradle Wrapper (Unix)
├── gradlew.bat           # Gradle Wrapper (Windows)
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
└── src/
    ├── main/
    │   └── java/
    └── test/
        └── java/
```

## Archivo `build.gradle` básico

```groovy
plugins {
    id 'java'
}

group = 'com.ejemplo'
version = '1.0.0'
sourceCompatibility = '11'

repositories {
    mavenCentral()
}

dependencies {
    testImplementation 'junit:junit:4.13.2'
}

test {
    useJUnitPlatform()
}
```

## Archivo `build.gradle.kts` (Kotlin DSL)

```kotlin
plugins {
    java
}

group = "com.ejemplo"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.0")
}

tasks.test {
    useJUnitPlatform()
}
```

## Comandos principales

| Comando | Descripción |
|---------|-------------|
| `gradle build` | Compila el proyecto y ejecuta las pruebas |
| `gradle test` | Ejecuta solo las pruebas |
| `gradle clean` | Elimina el directorio `build/` |
| `gradle tasks` | Lista todas las tareas disponibles |
| `gradle dependencies` | Muestra el árbol de dependencias |
| `./gradlew build` | Usa el Gradle Wrapper (recomendado) |

## Gradle Wrapper

El **Gradle Wrapper** (`gradlew`) es un script que permite ejecutar Gradle sin necesidad de instalarlo previamente. Garantiza que todos los colaboradores del proyecto usen la misma versión de Gradle.

```bash
# Ejecutar build con el wrapper
./gradlew build

# Ejecutar pruebas con el wrapper
./gradlew test
```

## Ciclo de vida de construcción

Gradle tiene tres fases en su ciclo de vida:

1. **Inicialización**: Determina qué proyectos participan en la construcción.
2. **Configuración**: Evalúa los scripts de construcción y configura las tareas.
3. **Ejecución**: Ejecuta las tareas seleccionadas en el orden correcto según sus dependencias.

## Gestión de dependencias

```groovy
dependencies {
    // Dependencia de compilación
    implementation 'org.springframework.boot:spring-boot-starter-web:3.1.0'
    
    // Solo para pruebas
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'
    
    // Selenium para pruebas E2E
    testImplementation 'org.seleniumhq.selenium:selenium-java:4.15.0'
    
    // Solo en tiempo de compilación (no en producción)
    compileOnly 'org.projectlombok:lombok:1.18.30'
}
```

## Gradle vs Maven

| Característica | Gradle | Maven |
|---------------|--------|-------|
| Lenguaje de configuración | Groovy/Kotlin DSL | XML |
| Rendimiento | Más rápido (caché incremental) | Más lento |
| Flexibilidad | Muy flexible | Más rígido |
| Curva de aprendizaje | Mayor | Menor |
| Estándar Android | ✅ Sí | ❌ No |

## Referencias

- [Documentación oficial de Gradle](https://docs.gradle.org/)
- [Gradle Guides](https://gradle.org/guides/)
- [Gradle en Android](https://developer.android.com/build)
