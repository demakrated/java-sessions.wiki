# 🟢 Sesión de Java: Funciones

## 1. Introducción
En Java, una **función** (también llamada **método**) es un bloque de código que realiza una tarea concreta.  
Las funciones permiten **organizar mejor el código**, hacerlo **más legible**, **evitar repetir instrucciones** y **reutilizar lógica**.  

### 🔎 ¿Por qué usar funciones?
Imagina que en tu programa necesitas calcular la suma de dos números en **muchos lugares distintos**.  
Podrías escribir el mismo código varias veces, pero eso genera problemas:
- Duplicación de código.  
- Dificultad para mantener y corregir errores (si hay un fallo, debes arreglarlo en todos los sitios).  
- Programas largos y difíciles de leer.  

Con una función, escribes el código **una sola vez** y lo llamas cada vez que lo necesites.  
Esto hace que:
- El programa sea **más corto** y **fácil de entender**.  
- El código se **reutilice** en diferentes partes.  
- Sea más sencillo **corregir errores** y **hacer cambios**.  

---

## 2. Sintaxis general
```java
modificador_de_acceso tipo_de_retorno nombreFuncion(parámetros) {
    // cuerpo de la función
    return valor; // solo si hay retorno
}

## 3. Funciones sin retorno (void)
Son funciones que ejecutan instrucciones, pero no devuelven valor.

```java
public class Example {
    public static void sayHello() {
        System.out.println("Hello, welcome to Java!");
    }

    public static void main(String[] args) {
        sayHello(); // llamada a la función
    }
}
```

## 4. Funciones con retorno
Una función puede devolver un valor usando return.
```java
public class Example {
    public static int sum(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int result = sum(5, 3);
        System.out.println("The sum is: " + result);
    }
}
```

## 5. Funciones con parámetros
Podemos pasar valores a la función para que los use en su ejecución.
```java
public class Example {
    public static void greet(String name) {
        System.out.println("Hello " + name + "!");
    }

    public static void main(String[] args) {
        greet("Alice");
        greet("Bob");
    }
}

## 6. Funciones con varios parámetros y retorno

```java
public class Example {
    public static double calculateAverage(int a, int b, int c) {
        return (a + b + c) / 3.0;
    }

    public static void main(String[] args) {
        double avg = calculateAverage(4, 6, 8);
        System.out.println("The average is: " + avg);
    }
}
```

## 7. Variables locales y ámbito (scope)
Las variables declaradas dentro de una función solo existen dentro de ella.
```java
public class Example {
    public static void showNumber() {
        int number = 10; // variable local
        System.out.println("The number is: " + number);
    }

    public static void main(String[] args) {
        showNumber();
        // System.out.println(number); // ERROR: number no existe aquí
    }
}
```
## 8. Ejercicios prácticos
Intenta resolverlos para practicar lo aprendido:

1- Crea una función multiply que reciba dos enteros y devuelva su producto.
2- Haz una función isEven que devuelva true si un número es par y false si es impar.
3- Escribe una función maxOfThree que reciba tres enteros y devuelva el mayor de ellos.
4- Crea una función printTable que reciba un número y muestre su tabla de multiplicar del 1 al 10.
5- Programa una función factorial que reciba un entero y devuelva su factorial (ej. factorial(5) = 120).

## 9. Conclusión
Las funciones en Java son la base para organizar programas más grandes.
Permiten dividir problemas complejos en partes pequeñas, cada una con una responsabilidad clara.
