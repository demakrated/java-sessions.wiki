# **Sesión: Algoritmos de Ordenamiento en Java**

## **Objetivo**  
Comprender y aplicar dos algoritmos fundamentales de ordenamiento: **Bubble Sort** y **Selection Sort**, analizando su funcionamiento a través de pseudocódigo y luego implementándolos en Java.

---

## **1. ¿Por qué necesitamos ordenar?**
El ordenamiento es fundamental en programación porque:
- ✔ Permite buscar datos más rápido.
- ✔ Facilita la organización de estructuras de datos.
- ✔ Se usa en muchos algoritmos más avanzados.

---

## **2. Bubble Sort**  
### **Concepto**  
Bubble Sort compara elementos adyacentes e intercambia aquellos que están en el orden incorrecto. Este proceso se repite hasta que la lista esté ordenada.

### **Pseudocódigo**
```
BUBBLE_SORT(array):
    Para i desde 0 hasta longitud(array) - 1:
        Para j desde 0 hasta longitud(array) - i - 1:
            Si array[j] > array[j+1]:
                Intercambiar array[j] y array[j+1]
```

🔹 **Mejor caso (lista ordenada):** O(n)  
🔹 **Peor caso (lista invertida):** O(n²)  

---

## **3. Selection Sort**  
### **Concepto**  
Selection Sort encuentra el elemento más pequeño de la lista y lo coloca en su posición final. Luego, repite este proceso con el resto de la lista.

### **Pseudocódigo**
```
SELECTION_SORT(array):
    Para i desde 0 hasta longitud(array) - 1:
        minIndex = i
        Para j desde i+1 hasta longitud(array):
            Si array[j] < array[minIndex]:
                minIndex = j
        Intercambiar array[i] y array[minIndex]
```

🔹 **Complejidad en todos los casos:** O(n²)  
🔹 **Menos intercambios que Bubble Sort.**  

---

## **4. Visualización (GIFs)**
🔄 **Bubble Sort en acción:**
![Bubble Sort](https://upload.wikimedia.org/wikipedia/commons/c/c8/Bubble-sort-example-300px.gif)

🔄 **Selection Sort en acción:**
![Selection Sort](https://upload.wikimedia.org/wikipedia/commons/9/94/Selection-Sort-Animation.gif)

---

## **Caso Práctico**
Implementa ambos algoritmos en Java, aplicándolos a un array de números desordenados.