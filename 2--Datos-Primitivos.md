# Tipos de Datos Primitivos en Java

## 1. Introducción
En Java, los tipos de datos primitivos son las unidades básicas de almacenamiento de datos. No son objetos y se almacenan directamente en la memoria para optimizar el rendimiento.

Java proporciona **ocho tipos de datos primitivos**:

- `byte`
- `short`
- `int`
- `long`
- `float`
- `double`
- `char`
- `boolean`

## 2. Tipos Numéricos Enteros
Estos tipos se utilizan para representar números enteros.

### 2.1 byte
- **Tamaño:** 8 bits
- **Rango:** -128 a 127
- **Ejemplo:**
  
```java
byte edad = 25;
```

### 2.2 short
- **Tamaño:** 16 bits
- **Rango:** -32,768 a 32,767
- **Ejemplo:**

```java
short temperature = 32000;
```

### 2.3 int (Entero)
- **Tamaño:** 32 bits
- **Rango:** -2,147,483,648 a 2,147,483,647
- **Ejemplo:**

```java
int people = 1500000;
```

### 2.4 long
- **Tamaño:** 64 bits
- **Rango:** -9,223,372,036,854,775,808 a 9,223,372,036,854,775,807
- **Ejemplo:**

```java
long distance = 9223372036854775807L;
```

## 3. Tipos Numéricos de Punto Flotante
Estos tipos se utilizan para representar números con decimales.

### 3.1 float
- **Tamaño:** 32 bits
- **Rango:** Aproximadamente ±3.4e38
- **Ejemplo:**

```java
float price = 12.99f;
```

### 3.2 double
- **Tamaño:** 64 bits
- **Rango:** Aproximadamente ±1.8e308
- **Ejemplo:**

```java
double pi = 3.141592653589793;
```

## 4. Tipo de Caracter
### 4.1 char
- **Tamaño:** 16 bits (caracteres en formato Unicode)
- **Ejemplo:**

```java
char letter = 'A';
```

## 5. Tipo Booleano
### 5.1 boolean
- **Valores posibles:** `true` o `false`
- **Ejemplo:**

```java
boolean isJAvaAwesome = true;
```

## 6. Conversión de Tipos de Datos
Java permite conversiones entre tipos de datos, pero algunas requieren conversión explícita (**casting**).

### Conversión Implícita (Widening Casting)
Se realiza automáticamente cuando convertimos un tipo más pequeño en uno más grande.

```java
int intNumber = 100;
double decimalNumber = intNumber; // Conversión automática
```

### Conversión Explícita (Narrowing Casting)
Se necesita un **casting** para convertir un tipo más grande a uno más pequeño.

```java
double decimalNumber = 9.78;
int intNumber = (int) decimalNumber; // Conversión manual
```

## 7. Tabla de tipos datos primitivos

| Tipo | Tamaño | Valor por defecto | Ejemplo |
|------|--------|------------------|---------|
| `byte` | 8 bits | 0 | `byte b = 100;` |
| `short` | 16 bits | 0 | `short s = 32000;` |
| `int` | 32 bits | 0 | `int num = 100000;` |
| `long` | 64 bits | 0L | `long bigNum = 10000000000L;` |
| `float` | 32 bits | 0.0f | `float price = 10.99f;` |
| `double` | 64 bits | 0.0 | `double pi = 3.14159;` |
| `char` | 16 bits | '\u0000' | `char letter = 'A';` |
| `boolean` | 1 bit | false | `boolean isJavaFun = true;` |

## 8. Ejercicios Prácticos
### Ejercicio 1: Declaración de Variables
Declara e imprime en consola variables de cada tipo primitivo en Java.

```java
public class PrimitiveTypes {
    public static void main(String[] args) {
        byte b = 10;
        short s = 200;
        int i = 30000;
        long l = 4000000000L;
        float f = 5.75f;
        double d = 19.99;
        char c = 'J';
        boolean bool = true;

        System.out.println("byte: " + b);
        System.out.println("short: " + s);
        System.out.println("int: " + i);
        System.out.println("long: " + l);
        System.out.println("float: " + f);
        System.out.println("double: " + d);
        System.out.println("char: " + c);
        System.out.println("boolean: " + bool);
    }
}
```

### Ejercicio 2: Casting de Tipos
Escribe un programa que haga lo siguiente:
- Declara un número decimal (`double`).
- Convierte el número a `int`.
- Imprime ambos valores en la consola.

```java
public class Casting {
    public static void main(String[] args) {
        double decimalNumber = 9.99;
        int intNumber = (int) decimalNumber;
        
        System.out.println("decimal Number: " + decimalNumber);
        System.out.println("After casting: " + intNumber);
    }
}
```

### Ejercicio 3: Operaciones con Tipos Primitivos
Escribe un programa que realice operaciones matemáticas con diferentes tipos de datos primitivos.

```java
public class Operations {
    public static void main(String[] args) {
        int a = 10;
        int b = 3;
        double res = (double) a / b;
        
        System.out.println("Div: " + res);
    }
}
```

## 9. Conclusión
Los tipos de datos primitivos en Java son fundamentales para la programación eficiente. Comprender su uso y las conversiones entre ellos es esencial para escribir código optimizado y libre de errores.

