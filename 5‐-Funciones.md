# **Sesión: Introducción a las Funciones en Java**  

## **Objetivo**  
Comprender qué son las funciones en Java, cómo declararlas, llamarlas y usarlas para organizar el código de manera eficiente.  

---

## **1. ¿Qué es una función?**  
Una función (o método en Java) es un bloque de código reutilizable que realiza una tarea específica.  

### **Beneficios de usar funciones:**  
✔ Facilitan la reutilización del código.  
✔ Mejoran la organización y legibilidad.  
✔ Permiten dividir un problema en partes más pequeñas.  

---

## **2. Sintaxis de una función en Java**  
```java
public static int add(int a, int b) {
    return a + b;
}
```
### **Explicación:**  
- `public static` → Modificadores de acceso (por ahora usamos `static` para no necesitar objetos).  
- `int` → Tipo de dato que devuelve la función.  
- `add` → Nombre de la función.  
- `(int a, int b)` → Parámetros que recibe la función.  
- `return a + b;` → Devuelve el resultado de la suma.  

---

## **3. Llamando una función**  
```java
public class Main {
    public static void main(String[] args) {
        int result = add(5, 3);
        System.out.println("The sum is: " + result);
    }

    public static int add(int a, int b) {
        return a + b;
    }
}
```

---

## **4. Funciones sin retorno (void)**  
Si una función no necesita devolver un valor, usamos `void`.  

```java
public static void greet(String name) {
    System.out.println("Hello, " + name + "!");
}
```

**Llamada de la función:**  
```java
greet("Alice"); // Output: Hello, Alice!
```

---

## **5. Parámetros y Argumentos**  
- **Parámetros**: Son las variables que se definen en la función.  
- **Argumentos**: Son los valores que se pasan al llamar la función.  

Ejemplo con múltiples parámetros:  
```java
public static double multiply(double x, double y) {
    return x * y;
}
```

Llamada de la función:  
```java
double product = multiply(4.5, 2.0);
System.out.println("Product: " + product);
```

---

## **6. Funciones con Arrays y Listas**  
Las funciones pueden recibir y devolver arrays o listas.  

```java
public static int sumArray(int[] numbers) {
    int sum = 0;
    for (int num : numbers) {
        sum += num;
    }
    return sum;
}
```

Llamada de la función:  
```java
int[] values = {1, 2, 3, 4, 5};
int total = sumArray(values);
System.out.println("Total sum: " + total);
```

---

## **7. Funciones Recursivas**  
Una función puede llamarse a sí misma para resolver problemas repetitivos.  

```java
public static int factorial(int n) {
    if (n == 0) {
        return 1;
    }
    return n * factorial(n - 1);
}
```

Llamada de la función:  
```java
int result = factorial(5);
System.out.println("Factorial: " + result);
```

---

## **Conclusión**  
✔ Las funciones ayudan a organizar y reutilizar el código.  
✔ Pueden devolver valores (`return`) o ser `void`.  
✔ Se pueden usar con parámetros, arrays y recursión.  

---

### **Ejercicio Práctico**  
Escribe una función en Java que reciba una lista de números enteros y devuelva el número más grande de la lista. Luego, pruébala en `main`.

1. Crea una función multiply que reciba dos enteros y devuelva su producto.
2. Haz una función isEven que devuelva true si un número es par y false si es impar.
3. Escribe una función maxOfThree que reciba tres enteros y devuelva el mayor de ellos.
4. Crea una función printTable que reciba un número y muestre su tabla de multiplicar del 1 al 10.
5. Programa una función factorial que reciba un entero y devuelva su factorial (ej. factorial(5) = 120).
