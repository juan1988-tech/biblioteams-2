# Esperas Explícitas con Selenium: Cómo configurarlas

## Introducción

Uno de los desafíos más comunes en la automatización de pruebas con Selenium es la **sincronización**: el código de prueba se ejecuta mucho más rápido que la interfaz web. Si Selenium intenta interactuar con un elemento antes de que esté disponible en la página, la prueba fallará.

Para resolver esto, Selenium ofrece tres tipos de esperas:
1. **Esperas implícitas** (Implicit Waits)
2. **Esperas explícitas** (Explicit Waits) ← *Tema de esta investigación*
3. **Esperas fluidas** (Fluent Waits)

---

## ¿Qué son las Esperas Explícitas?

Las **esperas explícitas** son un mecanismo que pausa la ejecución del código hasta que se cumpla una **condición específica** o se agote un tiempo máximo de espera. A diferencia de las esperas implícitas (que esperan un tiempo fijo para *cualquier* elemento), las explícitas esperan por una condición concreta en un elemento particular.

**Ventajas de las esperas explícitas:**
- Solo esperan lo necesario (más eficientes que Thread.sleep)
- Son precisas: esperan exactamente la condición que necesitas
- Son más robustas frente a variaciones de velocidad de red/servidor
- Facilitan la depuración cuando fallan

---

## Configuración básica en Java

### Dependencias (Maven)

```xml
<dependencies>
    <!-- Selenium Java -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- JUnit 5 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Dependencias (Gradle)

```groovy
dependencies {
    testImplementation 'org.seleniumhq.selenium:selenium-java:4.15.0'
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.0'
}
```

---

## Clases principales para esperas explícitas

### `WebDriverWait`
Es la clase principal para implementar esperas explícitas. Se crea con:
- El **driver** (instancia del navegador)
- La **duración máxima** de espera

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

// Crear la espera explícita (máximo 10 segundos)
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
```

### `ExpectedConditions`
Clase con condiciones predefinidas que se usan junto con `WebDriverWait`:

```java
import org.openqa.selenium.support.ui.ExpectedConditions;
```

---

## Condiciones de espera más usadas

### 1. Esperar a que un elemento sea visible

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

// Esperar a que el elemento con id="titulo-libro" sea visible
WebElement titulo = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("titulo-libro"))
);
```

### 2. Esperar a que un elemento sea clickeable

```java
// Esperar a que el botón "Buscar" sea clickeable
WebElement botonBuscar = wait.until(
    ExpectedConditions.elementToBeClickable(By.cssSelector("button.btn-buscar"))
);
botonBuscar.click();
```

### 3. Esperar a que el texto de un elemento sea específico

```java
// Esperar a que el elemento tenga el texto "Cargando..."
wait.until(
    ExpectedConditions.textToBePresentInElementLocated(
        By.id("estado"), "Cargando..."
    )
);
```

### 4. Esperar a que un elemento desaparezca

```java
// Esperar a que el spinner de carga desaparezca
wait.until(
    ExpectedConditions.invisibilityOfElementLocated(By.className("spinner-carga"))
);
```

### 5. Esperar a que la URL contenga un texto

```java
// Esperar a que la URL contenga "/catalogo"
wait.until(ExpectedConditions.urlContains("/catalogo"));
```

### 6. Esperar a que el título de la página sea específico

```java
// Esperar a que el título de la página sea "Biblioteams"
wait.until(ExpectedConditions.titleIs("Biblioteams"));
```

### 7. Esperar a que el número de elementos sea específico

```java
// Esperar a que haya al menos 5 tarjetas de libros
wait.until(
    ExpectedConditions.numberOfElementsToBeMoreThan(
        By.className("tarjeta-libro"), 4
    )
);
```

---

## Ejemplo completo: Prueba de búsqueda en catálogo

```java
import org.junit.jupiter.api.*;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.*;
import java.time.Duration;
import java.util.List;

public class BusquedaCatalogoTest {
    
    private WebDriver driver;
    private WebDriverWait wait;
    
    @BeforeEach
    void setUp() {
        // Configurar ChromeDriver
        driver = new ChromeDriver();
        driver.manage().window().maximize();
        
        // Configurar espera explícita de 10 segundos
        wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }
    
    @Test
    void debeBuscarLibroPorTitulo() {
        // 1. Navegar a la página
        driver.get("https://biblioteams-2.vercel.app/catalogo");
        
        // 2. Esperar a que el campo de búsqueda sea visible
        WebElement campoBusqueda = wait.until(
            ExpectedConditions.visibilityOfElementLocated(
                By.cssSelector("input[placeholder='Buscar libro...']")
            )
        );
        
        // 3. Escribir en el campo de búsqueda
        campoBusqueda.sendKeys("Clean Code");
        
        // 4. Esperar a que el botón de búsqueda sea clickeable y hacer clic
        WebElement botonBuscar = wait.until(
            ExpectedConditions.elementToBeClickable(
                By.cssSelector("button[type='submit']")
            )
        );
        botonBuscar.click();
        
        // 5. Esperar a que los resultados carguen (spinner desaparezca)
        wait.until(
            ExpectedConditions.invisibilityOfElementLocated(
                By.className("loading-spinner")
            )
        );
        
        // 6. Verificar que se muestran resultados
        List<WebElement> resultados = wait.until(
            ExpectedConditions.presenceOfAllElementsLocatedBy(
                By.className("libro-card")
            )
        );
        
        Assertions.assertFalse(resultados.isEmpty(), 
            "Debe haber al menos un resultado para 'Clean Code'");
    }
    
    @AfterEach
    void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

---

## Condiciones de espera personalizadas

Puedes crear condiciones personalizadas cuando las predefinidas no son suficientes:

```java
import org.openqa.selenium.support.ui.ExpectedCondition;

// Esperar a que el conteo de libros en el catálogo sea mayor a un número
ExpectedCondition<Boolean> hayLibrosSuficientes = driver -> {
    List<WebElement> libros = driver.findElements(By.className("libro-card"));
    return libros.size() > 5;
};

wait.until(hayLibrosSuficientes);
```

---

## Esperas explícitas vs Esperas implícitas vs Thread.sleep

| Tipo | Descripción | Uso recomendado |
|------|-------------|-----------------|
| **Thread.sleep(ms)** | Pausa fija incondicional | ❌ Nunca (antipatrón) |
| **Espera implícita** | Espera global para todos los `findElement` | ⚠️ Solo para casos simples |
| **Espera explícita** | Espera por condición específica | ✅ Recomendado |
| **Espera fluida** | Espera con frecuencia de sondeo configurable | ✅ Para casos avanzados |

### ¿Por qué NO usar Thread.sleep?

```java
// ❌ MAL: Espera 5 segundos SIEMPRE, aunque el elemento cargue en 0.5s
Thread.sleep(5000);
WebElement elemento = driver.findElement(By.id("resultado"));

// ✅ BIEN: Espera máximo 10s, pero continúa tan pronto como el elemento aparezca
WebElement elemento = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("resultado"))
);
```

---

## Espera Fluida (Fluent Wait) - Avanzado

La **espera fluida** permite configurar:
- El tiempo máximo de espera
- La frecuencia de sondeo (polling frequency)
- Las excepciones que se deben ignorar durante la espera

```java
import org.openqa.selenium.support.ui.FluentWait;
import org.openqa.selenium.NoSuchElementException;

FluentWait<WebDriver> fluentWait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))        // Máximo 30 segundos
    .pollingEvery(Duration.ofSeconds(2))        // Revisar cada 2 segundos
    .ignoring(NoSuchElementException.class);    // Ignorar si no existe aún

WebElement elemento = fluentWait.until(
    driver -> driver.findElement(By.id("elemento-dinamico"))
);
```

---

## Errores comunes y soluciones

### Error: `TimeoutException`
```
org.openqa.selenium.TimeoutException: Expected condition failed
```
**Causa**: La condición no se cumplió en el tiempo máximo establecido.  
**Solución**: 
- Aumentar el tiempo de espera
- Verificar que el localizador (By) es correcto
- Comprobar que el elemento realmente aparece en la página

### Error: `StaleElementReferenceException`
```
org.openqa.selenium.StaleElementReferenceException: stale element reference
```
**Causa**: El elemento fue encontrado pero la página cambió y ya no es válido.  
**Solución**: Volver a buscar el elemento después de la acción que causa el cambio:

```java
// Después de una navegación o actualización, buscar el elemento nuevamente
wait.until(ExpectedConditions.stalenessOf(elementoViejo));
WebElement elementoNuevo = wait.until(
    ExpectedConditions.visibilityOfElementLocated(localizador)
);
```

---

## Configuración recomendada en proyectos

```java
public class ConfiguracionBase {
    
    protected WebDriver driver;
    protected WebDriverWait wait;
    
    // Tiempos de espera configurables
    private static final int TIMEOUT_LARGO = 30;    // Para cargas lentas
    private static final int TIMEOUT_NORMAL = 10;   // Para la mayoría de casos
    private static final int TIMEOUT_CORTO = 5;     // Para verificaciones rápidas
    
    @BeforeEach
    public void inicializar() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
        wait = new WebDriverWait(driver, Duration.ofSeconds(TIMEOUT_NORMAL));
    }
    
    @AfterEach
    public void limpiar() {
        if (driver != null) {
            driver.quit();
        }
    }
    
    // Método helper reutilizable
    protected WebElement esperarYObtener(By localizador) {
        return wait.until(
            ExpectedConditions.visibilityOfElementLocated(localizador)
        );
    }
    
    protected void esperarYHacerClick(By localizador) {
        wait.until(
            ExpectedConditions.elementToBeClickable(localizador)
        ).click();
    }
}
```

---

## Tabla de referencia: `ExpectedConditions` más usados

| Método | Descripción |
|--------|-------------|
| `visibilityOfElementLocated(By)` | El elemento es visible en pantalla |
| `elementToBeClickable(By)` | El elemento es visible y habilitado |
| `presenceOfElementLocated(By)` | El elemento existe en el DOM (no necesariamente visible) |
| `invisibilityOfElementLocated(By)` | El elemento no es visible |
| `textToBePresentInElementLocated(By, String)` | El elemento contiene el texto |
| `urlContains(String)` | La URL contiene el fragmento |
| `titleIs(String)` | El título de la página es exactamente el texto |
| `alertIsPresent()` | Hay una alerta de JavaScript activa |
| `numberOfElementsToBe(By, int)` | Hay exactamente N elementos |
| `stalenessOf(WebElement)` | El elemento se volvió "stale" (página cambió) |

---

## Referencias

- [Selenium - Waits (Documentación oficial)](https://www.selenium.dev/documentation/webdriver/waits/)
- [ExpectedConditions API](https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/support/ui/ExpectedConditions.html)
- [WebDriverWait API](https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/support/ui/WebDriverWait.html)
- [Selenium with Java - Baeldung](https://www.baeldung.com/selenium-webdriver-wait-element)
