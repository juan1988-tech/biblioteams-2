# Automatización de Pruebas

## ¿Qué es la Automatización de Pruebas?

La **automatización de pruebas** es el proceso de usar software especializado para controlar la ejecución de pruebas y comparar los resultados reales con los resultados esperados. A diferencia de las pruebas manuales, las pruebas automatizadas se ejecutan de manera programática, lo que permite mayor velocidad, repetibilidad y cobertura.

## ¿Por qué automatizar las pruebas?

- **Velocidad**: Las pruebas automatizadas corren mucho más rápido que las manuales.
- **Repetibilidad**: Se pueden ejecutar las mismas pruebas infinitas veces con resultados consistentes.
- **Retroalimentación temprana**: Detectan errores antes de que lleguen a producción.
- **Reducción de costos**: A largo plazo, reducen el costo del ciclo de QA.
- **Integración continua**: Se integran perfectamente con pipelines de CI/CD.
- **Cobertura de regresión**: Verifican que el código existente siga funcionando tras cambios.

## Tipos de pruebas automatizadas

### 1. Pruebas Unitarias (Unit Tests)
Prueban unidades individuales de código (funciones, métodos, clases) de forma aislada.

**Herramientas populares:**
- **Java**: JUnit, TestNG
- **JavaScript/TypeScript**: Jest, Vitest, Mocha
- **Python**: pytest, unittest
- **Ruby**: RSpec, MiniTest

```javascript
// Ejemplo con Jest (JavaScript)
describe('función suma', () => {
  test('suma dos números correctamente', () => {
    expect(suma(2, 3)).toBe(5);
  });
});
```

### 2. Pruebas de Integración (Integration Tests)
Verifican que varios módulos o servicios funcionan correctamente juntos.

```java
// Ejemplo con JUnit 5 (Java)
@SpringBootTest
class LibroServiceIntegrationTest {
    @Autowired
    private LibroService libroService;

    @Test
    void debeGuardarYRecuperarUnLibro() {
        Libro libro = new Libro("Clean Code", "Robert Martin");
        libroService.guardar(libro);
        
        Libro encontrado = libroService.buscarPorTitulo("Clean Code");
        assertNotNull(encontrado);
        assertEquals("Robert Martin", encontrado.getAutor());
    }
}
```

### 3. Pruebas End-to-End (E2E)
Simulan el comportamiento de un usuario real interactuando con la aplicación completa.

**Herramientas populares:**
- **Selenium WebDriver**: Control del navegador (Java, Python, Ruby, JS)
- **Playwright**: Moderno framework E2E de Microsoft
- **Cypress**: Pruebas E2E para aplicaciones web

### 4. Pruebas de Rendimiento (Performance Tests)
Evalúan la velocidad, escalabilidad y estabilidad bajo carga.

**Herramientas populares:**
- **JMeter**: Pruebas de carga HTTP
- **Gatling**: Pruebas de carga con Scala
- **k6**: Pruebas de rendimiento modernas

## La Pirámide de Pruebas

```
         /\
        /  \
       / E2E \        ← Pocas (lentas, costosas)
      /--------\
     /Integration\    ← Medianas
    /--------------\
   /   Unit Tests   \ ← Muchas (rápidas, baratas)
  /------------------\
```

La pirámide de pruebas sugiere tener:
- **Muchas** pruebas unitarias (base)
- **Medianas** pruebas de integración
- **Pocas** pruebas E2E (cima)

## Conceptos clave en automatización de pruebas

### Arrange-Act-Assert (AAA)
Patrón estándar para estructurar pruebas:

```java
@Test
void debeBuscarLibroPorISBN() {
    // Arrange (preparar)
    String isbn = "978-0-13-110362-7";
    Libro libroEsperado = new Libro("The C Programming Language", isbn);
    repositorio.guardar(libroEsperado);
    
    // Act (actuar)
    Libro resultado = servicio.buscarPorISBN(isbn);
    
    // Assert (verificar)
    assertEquals(libroEsperado.getTitulo(), resultado.getTitulo());
}
```

### Mocks y Stubs
Objetos que simulan dependencias externas para pruebas aisladas.

```java
// Usando Mockito (Java)
@ExtendWith(MockitoExtension.class)
class LibroServiceTest {
    @Mock
    private LibroRepositorio repositorioMock;
    
    @InjectMocks
    private LibroService servicio;
    
    @Test
    void debeRetornarLibrosCuandoExisten() {
        // Mock: simular el comportamiento del repositorio
        when(repositorioMock.findAll()).thenReturn(List.of(
            new Libro("Clean Code"), new Libro("Refactoring")
        ));
        
        List<Libro> libros = servicio.obtenerTodos();
        
        assertEquals(2, libros.size());
        verify(repositorioMock, times(1)).findAll();
    }
}
```

## Integración Continua (CI) con pruebas automatizadas

Las pruebas automatizadas se integran en pipelines de CI/CD para ejecutarse automáticamente en cada commit:

```yaml
# Ejemplo: GitHub Actions
name: Pruebas automatizadas

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configurar Java
        uses: actions/setup-java@v4
        with:
          java-version: '17'
      - name: Ejecutar pruebas
        run: ./gradlew test
      - name: Publicar resultados
        uses: actions/upload-artifact@v4
        with:
          name: resultados-pruebas
          path: build/reports/tests/
```

## Herramientas de automatización de pruebas más usadas

| Herramienta | Tipo | Lenguaje |
|-------------|------|----------|
| JUnit 5 | Unit/Integration | Java |
| TestNG | Unit/Integration | Java |
| Selenium | E2E | Multi-lenguaje |
| Playwright | E2E | JS/TS/Python/Java |
| Cypress | E2E | JavaScript |
| Jest | Unit | JavaScript |
| pytest | Unit/Integration | Python |
| RSpec | Unit/Integration | Ruby |
| Cucumber | BDD | Multi-lenguaje |

## Buenas prácticas

1. **Pruebas independientes**: Cada prueba debe poder ejecutarse sola sin depender de otras.
2. **Pruebas deterministas**: Siempre deben dar el mismo resultado.
3. **Pruebas rápidas**: Las unitarias deben correr en milisegundos.
4. **Nombres descriptivos**: El nombre debe describir qué verifica la prueba.
5. **Una aserción por prueba**: Siempre que sea posible, verificar una sola cosa.
6. **Datos de prueba controlados**: No depender de datos externos que puedan cambiar.

## Referencias

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [Testing Patterns - Martin Fowler](https://martinfowler.com/testing/)
- [Google Testing Blog](https://testing.googleblog.com/)
