# Estructuras de Control en Java

## 1. Introducción
Las estructuras de control en Java permiten modificar el flujo de ejecución de un programa. Se dividen en dos grandes categorías:

1. **Estructuras condicionales**: Permiten tomar decisiones en función de ciertas condiciones.
2. **Estructuras de repetición**: Permiten ejecutar un bloque de código varias veces.

## 2. Estructuras Condicionales
Las estructuras condicionales permiten ejecutar distintos bloques de código dependiendo del valor de una condición.

### 2.1 If-Else
La estructura `if-else` evalúa una condición y ejecuta un bloque de código si la condición es verdadera.

```java
public class IfElseExample {
    public static void main(String[] args) {
        int number = 10;

        if (number > 0) {
            System.out.println("The number is positive.");
        } else {
            System.out.println("The number is not positive.");
        }
    }
}
```

### 2.2 Switch
La estructura `switch` permite comparar una variable con múltiples valores posibles.

```java
public class SwitchExample {
    public static void main(String[] args) {
        int day = 3;

        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            default:
                System.out.println("Invalid day");
        }
    }
}
```

## 3. Estructuras de Repetición
Las estructuras de repetición permiten ejecutar un bloque de código varias veces según una condición.

### 3.1 For Loop
El bucle `for` se usa cuando sabemos cuántas veces queremos repetir un bloque de código.

```java
public class ForLoopExample {
    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Iteration: " + i);
        }
    }
}
```

### 3.2 While Loop
El bucle `while` se usa cuando queremos repetir un bloque de código mientras una condición sea verdadera.

```java
public class WhileLoopExample {
    public static void main(String[] args) {
        int count = 1;

        while (count <= 5) {
            System.out.println("Count: " + count);
            count++;
        }
    }
}
```

### 3.3 Do-While Loop
El bucle `do-while` es similar al `while`, pero garantiza que el bloque de código se ejecute al menos una vez.

```java
public class DoWhileExample {
    public static void main(String[] args) {
        int number = 1;

        do {
            System.out.println("Number: " + number);
            number++;
        } while (number <= 5);
    }
}
```

## 4. Tabla Resumen

| **Category**                 | **Operator/Syntax** | **Description** |
|------------------------------|--------------------|----------------|
| **Arithmetic Operators**     | `+`               | Addition       |
|                              | `-`               | Subtraction    |
|                              | `*`               | Multiplication |
|                              | `/`               | Division       |
|                              | `%`               | Modulus (Remainder) |
| **Loop Syntax**              | `for`             | `for(initialization; condition; update) { // code }` |
|                              | `while`           | `while(condition) { // code }` |
|                              | `do-while`        | `do { // code } while(condition);` |
| **Boolean Comparators**      | `==`              | Equal to       |
|                              | `!=`              | Not equal to   |
|                              | `>`               | Greater than   |
|                              | `<`               | Less than      |
|                              | `>=`              | Greater than or equal to |
|                              | `<=`              | Less than or equal to |
| **Boolean Operators**        | `&&`              | Logical AND    |
|                              | `\|\|`              | Logical OR     |
|                              | `!`               | Logical NOT    |


## 5. Ejercicios Prácticos

### Ejercicio 1: Uso de If-Else
Escribe un programa que determine si un número ingresado por el usuario es par o impar.

```java
import java.util.Scanner;

public class EvenOddChecker {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a number: ");
        int number = scanner.nextInt();

        if (number % 2 == 0) {
            System.out.println("The number is even.");
        } else {
            System.out.println("The number is odd.");
        }
    }
}
```

### Ejercicio 2: Uso de Bucle For
Escribe un programa que imprima los primeros 10 números naturales.

```java
public class NaturalNumbers {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            System.out.println(i);
        }
    }
}
```

### Ejercicio 3: Uso de While Loop
Escribe un programa que cuente regresivamente desde 5 hasta 1 usando `while`.

```java
public class Countdown {
    public static void main(String[] args) {
        int count = 5;
        
        while (count > 0) {
            System.out.println(count);
            count--;
        }
    }
}
```

## 5. Conclusión
Las estructuras de control son fundamentales en la programación en Java, ya que permiten modificar el flujo de ejecución del programa según condiciones y repetir acciones según sea necesario. Es importante practicar con diferentes tipos de condiciones y bucles para desarrollar una comprensión sólida de su uso.

