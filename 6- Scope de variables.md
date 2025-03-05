# **Sesión: Scope de las Variables en Java**  

## **Objetivo**  
Comprender el alcance (scope) de las variables en Java, cómo se comportan dentro de diferentes bloques de código y evitar errores comunes.  

---

## **1. ¿Qué es el Scope de una Variable?**  
El scope de una variable determina **dónde** se puede acceder a ella en el código. Depende de dónde y cómo se declara la variable.  

Existen tres tipos principales de scope en Java (dentro de lo que hemos visto hasta ahora):  
1. **Scope de Variables Locales** (dentro de funciones o bloques).  
2. **Scope de Variables de Bloque** (`if`, `for`, `while`).  
3. **Scope de Variables Globales** (dentro de una clase, pero aún no hemos visto clases).  

---

## **2. Scope de Variables Locales**  
Las variables declaradas dentro de una función solo pueden usarse dentro de esa función.   

```java
public class Main {
    public static void main(String[] args) {
        int x = 10; // Variable local a main
        System.out.println("Value of x: " + x);
        printNumber(); // va a imprimir por consola de y=20
        // System.out.println(y); ❌ Error: 'y' no existe aquí
    }

    public static void printNumber() {
        int y = 20; // Variable local a printNumber
        System.out.println("Value of y: " + y);
    }
}
```

### **❌ Error común:** Intentar acceder a `y` en `main()` generará un error porque `y` solo existe dentro de `printNumber()`.  

---

## **3. Scope de Variables de Bloque**  
Las variables declaradas dentro de un bloque (`if`, `for`, `while`) solo existen dentro de ese bloque.  

```java
public class Main {
    public static void main(String[] args) {
        if (true) {
            int a = 50;
            System.out.println("Inside if block: " + a);
        }
        // System.out.println("Outside if block: " + a); ❌ Error: 'a' no existe aquí
    }
}
```

### **Otro ejemplo con loops:**  
```java
public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println("Loop index: " + i);
        }
        // System.out.println("After loop: " + i); ❌ Error: 'i' no existe aquí
    }
}
```

---

## **4. Variables con el Mismo Nombre en Diferentes Scopes**  
Se pueden declarar variables con el mismo nombre en diferentes scopes, pero no dentro del mismo bloque.  

```java
public class Main {
    public static void main(String[] args) {
        int number = 100; // Variable en el scope de main

        if (true) {
            int number = 50; // ❌ Error: 'number' ya existe en este scope
        }
    }
}
```

Para evitar errores, es mejor usar nombres únicos o redefinir la variable en un nuevo bloque.  

```java
public class Main {
    public static void main(String[] args) {
        int number = 100;

        if (true) {
            int newNumber = 50; // ✅ Permitido, ya que es una variable diferente
            System.out.println("Inside block: " + newNumber);
        }
    }
}
```

---

## **5. Variables Globales (Limitado en este punto)**  
Aún no hemos visto clases, pero en el futuro aprenderemos sobre variables globales que existen en toda la clase.  
Por ahora, todas nuestras variables deben estar dentro de funciones y seguir las reglas de scope explicadas.  

---

## **Conclusión**  
✔ Las variables **locales** solo existen dentro de la función donde se declaran.  
✔ Las variables **de bloque** solo existen dentro del `if`, `for` o `while` donde se crean.  
✔ No se pueden declarar variables con el mismo nombre en el mismo scope.  
✔ No hay variables **globales** todavía, ya que no hemos visto clases.  

---

### **Ejercicio Práctico**  
Crea un programa que declare una variable dentro de un `for` y trate de acceder a ella fuera del loop. Luego, corrige el error usando una variable declarada antes del loop.  