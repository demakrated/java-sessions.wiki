# Lenguajes Compilados vs. Lenguajes Interpretados  

## 1️⃣ ¿Qué es un lenguaje compilado?  
Un lenguaje compilado es aquel en el que el código fuente es transformado completamente en un archivo ejecutable antes de ser ejecutado. Esto se hace mediante un **compilador**, que traduce el código fuente a código máquina en un solo paso.  

### Ejemplos de lenguajes compilados  
- **C**  
- **C++**  
- **Go**  
- **Rust**  
- **Swift**  

### ✅ Ventajas  
✔ **Mayor rendimiento:** El código se convierte a instrucciones de bajo nivel optimizadas para la CPU.  
✔ **Distribución fácil:** No se necesita el código fuente, solo el ejecutable.  
✔ **Mayor seguridad:** El usuario final no ve el código fuente directamente.  

### ❌ Desventajas  
❌ **Proceso de desarrollo más lento:** Requiere compilar cada vez que se realiza un cambio en el código.  
❌ **Dependencia del sistema:** Un binario compilado para Windows no funcionará en Linux sin recompilar.  
❌ **Debugging más complejo:** Los errores pueden ser más difíciles de rastrear una vez compilado.  

---

## 2¿Qué es un lenguaje interpretado?  
Un lenguaje interpretado ejecuta el código línea por línea mediante un **intérprete** sin necesidad de una compilación previa.  

### Ejemplos de lenguajes interpretados  
- **Python**  
- **JavaScript**  
- **PHP**  
- **Ruby**  
- **Shell Script**  

### ✅ Ventajas  
✔ **Más flexible y portable:** Puede ejecutarse en cualquier sistema con el intérprete adecuado.  
✔ **Más fácil de depurar:** Se puede probar línea por línea sin necesidad de recompilar.  
✔ **Desarrollo más rápido:** Permite iteraciones más ágiles.  

### ❌ Desventajas  
❌ **Menor rendimiento:** Cada línea se traduce en tiempo de ejecución, lo que es más lento.  
❌ **Dependencia del intérprete:** Se necesita instalar el intérprete adecuado en cada sistema donde se ejecuta.  
❌ **Menor seguridad:** El código fuente suele estar disponible y puede ser leído o modificado fácilmente.  

---

## 3Lenguajes Híbridos (Compilados + Interpretados)
Algunos lenguajes combinan lo mejor de ambos mundos: primero se compilan a un código intermedio y luego se interpretan en tiempo de ejecución.  

### 🔹 Ejemplos de lenguajes híbridos  
- **Java (compila a bytecode y usa la JVM para ejecutarlo)**  
- **C# (compila a CIL y usa el .NET Runtime para ejecutarlo)**  
- **Python con PyPy (compilación JIT para acelerar la ejecución)**  

### ✅ Ventajas  
✔ **Buen balance entre rendimiento y portabilidad.**  
✔ **Optimización en tiempo de ejecución mediante compilación Just-In-Time (JIT).**  

### ❌ Desventajas  
❌ **Mayor consumo de memoria y tiempo de arranque.**  
❌ **Dependencia de entornos de ejecución específicos (JVM, .NET, etc.).**  

> Este va a ser nuestro caso de uso. Java y la JVM para su ejecución. Suficiente para entender los pros y contras de los lenguajes compilados y el control necesario para una buena programación

---

## 4¿Cuándo usar cada tipo de lenguaje?  
| **Caso**                              | **Recomendación**           |
|---------------------------------|--------------------------|
| Aplicaciones de alto rendimiento | 🔹 **Lenguaje compilado** (C, C++, Rust) |
| Scripts y automatización         | 🔹 **Lenguaje interpretado** (Python, Bash) |
| Aplicaciones multiplataforma     | 🔹 **Lenguaje híbrido** (Java, C#) |
| Desarrollo web (Frontend)        | 🔹 **Lenguaje interpretado** (JavaScript + Frameworks) |

---

## Conclusión  
No hay un tipo de lenguaje mejor que otro; todo depende del caso de uso. Los **lenguajes compilados** son ideales para rendimiento, mientras que los **interpretados** son más flexibles y rápidos de desarrollar. Los **híbridos** buscan combinar ambos enfoques.  

**Pregunta para reflexionar:** ¿Qué tipo de lenguaje crees que se adapta mejor si necesitas hacer un primer prototipo funcional para un clientee?
¿Y si necesitas reimplementar un proceso para un banco que maneja millones de datos? ¿En qué lenguaje concreto crees que se haría la implementación?