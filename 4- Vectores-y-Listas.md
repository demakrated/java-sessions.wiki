# Vectores y Listas en Java

## 1. Introducción
En esta sesión, aprenderemos a manejar **vectores** (arrays) y **listas** en Java, estructuras fundamentales para almacenar y manipular múltiples valores en un solo lugar.

---

## 2. Vectores en Java
### 2.1 ¿Qué es un Vector?
Un **vector** (array) es una estructura de datos que almacena elementos del mismo tipo en posiciones consecutivas de memoria.

### 2.2 Declaración e Inicialización
```java
int[] numbers = new int[5]; // Vector de 5 enteros
```
También se puede inicializar directamente:
```java
int[] numbers = {10, 20, 30, 40, 50};
```

### 2.3 Acceder a Elementos
Los índices en Java empiezan desde `0`.
```java
System.out.println(numbers[2]); // Imprime 30
```

### 2.4 Recorrer un Vector
Usando un **bucle for**:
```java
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```
Usando **for-each**:
```java
for (int num : numbers) {
    System.out.println(num);
}
```

---

## 3. Listas en Java (ArrayList)
### 3.1 ¿Qué es un ArrayList?
`ArrayList` es una colección dinámica que permite agregar y eliminar elementos sin necesidad de definir un tamaño fijo.

### 3.2 Importar la Clase
```java
import java.util.ArrayList;
```

### 3.3 Declarar e Inicializar un ArrayList
```java
ArrayList<String> names = new ArrayList<>();
```

### 3.4 Agregar Elementos
```java
names.add("Alice");
names.add("Bob");
names.add("Charlie");
```

### 3.5 Acceder a Elementos
```java
System.out.println(names.get(1)); // Imprime Bob
```

### 3.6 Recorrer un ArrayList
Usando **for**:
```java
for (int i = 0; i < names.size(); i++) {
    System.out.println(names.get(i));
}
```
Usando **for-each**:
```java
for (String name : names) {
    System.out.println(name);
}
```
> Más adelante veremos en detalle el uso de for-each con los iteradores
### 3.7 Eliminar un Elemento
```java
names.remove("Bob");
```

### 3.8 Uso de ArrayList con Diferentes Tipos de Datos
#### ArrayList de Números Enteros
```java
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(10);
numbers.add(20);
numbers.add(30);

for (int num : numbers) {
    System.out.println(num);
}
```

#### ArrayList de Objetos Personalizados
Podemos crear una clase y almacenar objetos en un `ArrayList`.
```java
import java.util.ArrayList;

class Student {
    String name;
    int age;
    
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        ArrayList<Student> students = new ArrayList<>();
        students.add(new Student("Alice", 20));
        students.add(new Student("Bob", 22));
        
        for (Student s : students) {
            System.out.println("Name: " + s.name + ", Age: " + s.age);
        }
    }
}
```

#### ArrayList de ArrayLists
También es posible almacenar listas dentro de listas.
```java
ArrayList<ArrayList<Integer>> matrix = new ArrayList<>();

for (int i = 0; i < 3; i++) {
    matrix.add(new ArrayList<>());
    for (int j = 0; j < 3; j++) {
        matrix.get(i).add(i + j);
    }
}

for (ArrayList<Integer> row : matrix) {
    System.out.println(row);
}
```

---

## 4. Ejercicio Práctico
### Objetivo
- Crear un programa que almacene las calificaciones de un estudiante en un **vector**.
- Calcular y mostrar el promedio.
- Guardar los nombres de los estudiantes en un **ArrayList** y mostrarlos.

<details>

<summary>Código Base</summary>

```java
import java.util.ArrayList;
import java.util.Scanner;

public class StudentRecords {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        // Vector para almacenar calificaciones
        double[] grades = new double[3];
        System.out.println("Enter 3 grades:");
        for (int i = 0; i < grades.length; i++) {
            grades[i] = scanner.nextDouble();
        }
        
        // Calcular promedio
        double sum = 0;
        for (double grade : grades) {
            sum += grade;
        }
        double average = sum / grades.length;
        System.out.println("Average grade: " + average);
        
        // ArrayList para almacenar nombres
        ArrayList<String> students = new ArrayList<>();
        System.out.println("Enter student names (type 'exit' to stop):");
        
        while (true) {
            String name = scanner.next();
            if (name.equals("exit")) break;
            students.add(name);
        }
        
        System.out.println("Student list:");
        for (String student : students) {
            System.out.println(student);
        }
        
        scanner.close();
    }
}
```
</details>
---

## 5. Conclusión
Los **vectores** y **ArrayLists** son herramientas esenciales para trabajar con colecciones de datos en Java. Practicar con ellos ayuda a mejorar la lógica y eficiencia en la programación.

