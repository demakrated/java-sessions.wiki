# Instalación de JDK 21 en Mac y Windows

## 1. Introducción
Java Development Kit (JDK) es el entorno necesario para compilar y ejecutar programas en Java. En esta guía, aprenderás cómo instalar JDK 21 en macOS y Windows, además de cómo ejecutar una clase Java.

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
> Si no está homebrew instalado seguir la documentación en el [sitio oficial](https://brew.sh/)
7
### 2.3 Configurar Java en macOS
Después de la instalación, crea un enlace simbólico para que macOS reconozca la versión instalada:
```sh
sudo ln -sfn $(brew --prefix openjdk@21)/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

---

## 3. Instalación en Windows
### 3.1 Chocolatey como package manager
Instalar chocolatey como package manager para windows. Abrir un PowerShell como administrador:
```sh
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### 3.2 Instalar JDK 21 con choco
```sh
choco install openjdk --version=21.0.1
```

### 3.3 Verificar la instalación
Cerrar la terminal y abrir una nueva:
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

## 5. Instalación de VSCode

### Windows
```sh
choco install vscode
```

### Mac
```sh
brew install --cask visual-studio-code
```

### Extensiones
- Extension Pack for Java
