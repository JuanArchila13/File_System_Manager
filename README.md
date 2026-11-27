# FILE-SYSTEM-MANAGER

## Descripción

**FILE-SYSTEM-MANAGER** es un proyecto académico escrito en C++ que simula el comportamiento básico de un sistema de archivos en memoria.

El programa representa archivos y directorios mediante tablas de directorio, metadatos y clusters enlazados. Permite almacenar el contenido de los archivos en bloques de tamaño fijo, además de consultar su ubicación y realizar operaciones habituales como crear, eliminar, copiar y mover archivos.

## Características

- Creación de archivos y directorios.
- Organización jerárquica de rutas.
- Almacenamiento de datos en clusters de 32 caracteres.
- Clusters enlazados para representar archivos mayores que un bloque.
- Metadatos con tamaño, ruta, extensión, permisos y fecha de creación.
- Eliminación y liberación de clusters.
- Copia de archivos entre directorios.
- Movimiento de archivos entre directorios.
- Visualización del estado de los clusters y las tablas de directorio.

## Modelo del sistema

### Metadata

Guarda la información asociada a archivos y directorios:

- Tamaño.
- Tipo: archivo o directorio.
- Ruta.
- Extensión.
- Permisos.
- Fecha de creación.

### Cluster

Representa un bloque físico de almacenamiento. Cada cluster contiene:

- Su número o posición.
- Una porción del contenido del archivo.
- La posición del siguiente cluster, o `-1` si es el último.

### DirecTable

Representa una entrada dentro de un directorio. Vincula el nombre de un elemento con su primer cluster y sus metadatos.

### Controller

Es el componente principal del simulador. Administra las tablas de directorios, los clusters disponibles y las operaciones sobre el sistema de archivos.

## Operaciones disponibles

| Operación | Descripción |
|---|---|
| `saveFile()` | Crea un archivo y divide su contenido en clusters. |
| `saveDirectory()` | Crea un directorio dentro de una ruta existente. |
| `deleteFile()` | Elimina un archivo y libera sus clusters. |
| `copyFile()` | Copia el contenido de un archivo a otra ruta. |
| `moveFile()` | Copia un archivo y elimina el original. |
| `viewClusters()` | Muestra el contenido y los enlaces de los clusters. |
| `printTables()` | Muestra las tablas de directorios y sus metadatos. |

## Compilación y ejecución

Se requiere un compilador compatible con C++, como G++:

```bash
g++ PROJECT.CPP -o file-system-manager
```

Ejecuta el programa desde la terminal:

```bash
./file-system-manager
```

En Windows, usando el ejecutable generado por G++:

```powershell
file-system-manager.exe
```

## Flujo de prueba

El método `init()` incluye una demostración automática que:

1. Crea el directorio `root`.
2. Guarda varios archivos dentro de `/root/`.
3. Elimina un archivo.
4. Copia y mueve archivos.
5. Muestra el estado final de los clusters y las tablas de directorio.

El programa principal crea una instancia de `Controller` y ejecuta `init()`.

## Estructura del proyecto

```text
FILE-SYSTEM-MANAGER/
├── PROJECT.CPP               Archivo principal del simulador
├── FileSystemManager/        Archivos relacionados con una versión del proyecto
├── FileSystemManagerFinal/   Archivos de la versión final
├── ProjectCopy/              Copia de trabajo del proyecto
├── a.exe                     Ejecutable de ejemplo
└── README.md                 Documentación del proyecto
```

## Limitaciones

- El sistema de archivos existe únicamente en memoria durante la ejecución.
- No hay una interfaz interactiva de consola para introducir comandos personalizados.
- Las rutas deben proporcionar el formato esperado, normalmente terminando en `/`.
- Las versiones incluidas en distintas carpetas representan etapas o variantes del desarrollo y pueden contener implementaciones distintas.

## Autor

Desarrollado por [Juan Archila](https://github.com/JuanArchila13).
