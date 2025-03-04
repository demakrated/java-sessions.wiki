# Instalación de JDK 21 en Mac y Ubuntu

## 1. Introducción
Java Development Kit (JDK) es el entorno necesario para compilar y ejecutar programas en Java. En esta guía, aprenderás cómo instalar JDK 21 en macOS y Ubuntu, además de cómo ejecutar una clase Java.

---

## 2. Instalación en macOS
### 2.1 Verificar si Java está instalado
Abre una terminal y ejecuta:
```sh
java -version
```
Si Java no está instalado o la versión es anterior, sigue los pasos de instalación.

### 2.2 Instalar JDK 21 con Homebrew
Si tienes Homebrew instalado, puedes usarlo para instalar OpenJDK 21 fácilmente:
```sh
brew install openjdk@21
```

### 2.3 Configurar Java en macOS
Después de la instalación, crea un enlace simbólico para que macOS reconozca la versión instalada:
```sh
sudo ln -sfn $(brew --prefix openjdk@21)/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

### 2.4 Configurar variables de entorno
Agrega estas líneas a tu archivo `~/.zshrc` o `~/.bashrc`:
```sh
echo 'export PATH="$(brew --prefix openjdk@21)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verifica la instalación ejecutando:
```sh
java -version
```

---

## 3. Instalación en Ubuntu
### 3.1 Actualizar los paquetes
Ejecuta el siguiente comando para asegurarte de que el sistema esté actualizado:
```sh
sudo apt update && sudo apt upgrade -y
```

### 3.2 Instalar JDK 21 con apt
```sh
sudo apt install openjdk-21-jdk -y
```

### 3.3 Verificar la instalación
```sh
java -version
```
Si la instalación fue exitosa, deberías ver un mensaje con la versión de Java instalada.

---

## 4. Ejecutar una Clase Java
### 4.1 Crear una Clase Java
Crea un archivo llamado `HelloWorld.java` con el siguiente código:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java 21!");
    }
}
```

### 4.2 Compilar el Archivo Java
En la terminal, navega hasta la ubicación del archivo y ejecuta:
```sh
javac HelloWorld.java
```
Esto generará un archivo `HelloWorld.class`.

### 4.3 Ejecutar el Programa
Ejecuta el siguiente comando:
```sh
java HelloWorld
```
Debería imprimirse en la consola:
```
Hello, Java 21!
```

---

## 5. Conclusión
Ahora tienes JDK 21 instalado y puedes compilar y ejecutar programas en Java. Practica creando más clases y ejecutándolas para familiarizarte con el entorno de desarrollo.

