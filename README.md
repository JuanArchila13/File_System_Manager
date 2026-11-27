
<div align="center">

# File System Manager

**An in-memory file system simulator built with C++.**

A practical implementation of file management, linked storage allocation,
directory structures, and metadata management.

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Operating Systems](https://img.shields.io/badge/Operating_Systems-475569?style=flat-square)
![Data Structures](https://img.shields.io/badge/Data_Structures-2563EB?style=flat-square)
![Academic Project](https://img.shields.io/badge/Academic_Project-64748B?style=flat-square)

</div>

---

## Overview

**File System Manager** is an academic project developed in C++ that simulates the fundamental behavior of a file system entirely in memory.

The project explores core operating system concepts, including hierarchical directory organization, file metadata management, linked storage allocation, and storage block reutilization.

Files are divided into fixed-capacity storage blocks called clusters. Each cluster references the next block in the sequence, allowing files to occupy multiple non-contiguous storage locations.

The implementation demonstrates how file system operations can be modeled using object-oriented programming and standard C++ data structures.

## Key Features

- File and directory creation.
- Hierarchical directory organization.
- Linked allocation using clusters of up to 32 bytes.
- Dynamic storage allocation and reutilization of released clusters.
- File metadata management.
- File deletion and storage deallocation.
- File copying and moving between directories.
- Basic path and duplicate-entry validation.
- Visualization of storage clusters and directory tables.
- Automated demonstration of file system operations.

## System Architecture

The simulator follows an object-oriented design in which the `Controller` coordinates file system operations and manages the internal storage structures.

```mermaid
flowchart TD
    A["Main Program"] --> B["Controller"]
    B --> C["Directory Tables"]
    B --> D["Cluster Storage"]
    B --> E["File"]
    C --> F["Directory Entry"]
    F --> G["Metadata"]
    F --> H["First Cluster"]
    E --> G
    H --> D
```

### Core Components

| Component | Responsibility |
|:---|:---|
| `Controller` | Coordinates file operations, directory management, and storage allocation. |
| `Metadata` | Stores file size, type, path, extension, permissions, and creation date. |
| `Cluster` | Represents a logical storage block containing data and a reference to the next cluster. |
| `DirecTable` | Represents a directory entry linking an element's name, metadata, and initial cluster. |
| `File` | Encapsulates file content and its associated metadata. |

## Storage Allocation Model

The simulator implements a linked allocation strategy in which file content is distributed across clusters with a maximum capacity of 32 bytes.

Each directory entry stores the index of the first cluster. Subsequent clusters are accessed by following their references until the end-of-file marker (`-1`) is reached.

```mermaid
flowchart LR
    A["Directory Entry"] --> B["Cluster 0<br/>32 bytes"]
    B --> C["Cluster 3<br/>32 bytes"]
    C --> D["Cluster 7<br/>16 bytes"]
    D --> E["End: -1"]
```

The diagram illustrates an 80-byte file distributed across three non-contiguous clusters.

When a file is deleted, its associated clusters are released and become available for subsequent allocation.

### Data Structures

| Structure | Purpose |
|:---|:---|
| `std::vector<Cluster>` | Stores and manages the collection of storage clusters. |
| `std::map` | Organizes directory paths and their associated entries. |
| `std::string` | Represents file content, paths, and textual metadata. |

## Supported Operations

| Method | Description |
|:---|:---|
| `saveFile()` | Creates a file and distributes its content across linked clusters. |
| `saveDirectory()` | Creates a directory within an existing path. |
| `deleteFile()` | Removes a file and releases its associated clusters. |
| `copyFile()` | Reconstructs file content and copies it to another directory. |
| `moveFile()` | Copies a file to a destination and removes the original if the copy succeeds. |
| `viewClusters()` | Displays cluster content and references. |
| `printTables()` | Displays directory entries and their metadata. |

## Technologies

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,git,github&perline=3" alt="Project technologies"/>

</div>

- **Programming Language:** C++
- **Standard Library:** STL containers and utilities
- **Programming Paradigm:** Object-Oriented Programming (OOP)
- **Storage Strategy:** Linked allocation
- **Compiler:** GNU C++ Compiler (G++)

## Getting Started

### Prerequisites

Make sure you have a C++ compiler installed with support for C++11 or later.

Verify your compiler installation:

```bash
g++ --version
```

### Clone the Repository

```bash
git clone https://github.com/JuanArchila13/FILE-SYSTEM-MANAGER.git
cd FILE-SYSTEM-MANAGER
```

### Compile and Run

#### Linux / macOS

```bash
g++ -std=c++11 PROJECT.CPP -o file-system-manager
./file-system-manager
```

#### Windows (PowerShell)

```powershell
g++ -std=c++11 PROJECT.CPP -o file-system-manager.exe
.\file-system-manager.exe
```

## Execution Workflow

The application includes a predefined demonstration implemented in the `Controller::init()` method.

The demonstration performs the following operations:

1. Creates a directory named `root`.
2. Creates files with different content sizes.
3. Deletes a file and releases its allocated clusters.
4. Creates additional files, allowing released clusters to be reused.
5. Copies a file to another directory.
6. Attempts to move a file to an existing destination entry.
7. Displays the final state of storage clusters.
8. Prints directory tables and associated metadata.

The application entry point creates a `Controller` instance and executes the demonstration:

```cpp
int main() {
    Controller controller;
    controller.init();
    return 0;
}
```

## Project Structure

```text
FILE-SYSTEM-MANAGER/
├── PROJECT.CPP
├── FileSystemManager/
├── FileSystemManagerFinal/
├── ProjectCopy/
├── a.exe
└── README.md
```

| File / Directory | Description |
|:---|:---|
| `PROJECT.CPP` | Main implementation of the file system simulator. |
| `FileSystemManager/` | Development version of the project. |
| `FileSystemManagerFinal/` | Alternative final implementation. |
| `ProjectCopy/` | Development working copy. |
| `a.exe` | Previously compiled example executable. |
| `README.md` | Project documentation. |

## Current Limitations

This project is an educational simulation rather than a production-ready file system.

- Storage exists exclusively in memory during execution.
- Data is not persisted after the application terminates.
- File permissions are stored as metadata but are not enforced.
- Directory paths must follow the expected format.
- Operations are executed through a predefined demonstration rather than an interactive command-line interface.
- Empty-file handling requires further validation.
- Different project directories may contain alternative implementations.

## Future Improvements

- [ ] Interactive command-line interface.
- [ ] Persistent storage using a virtual disk file.
- [ ] File and directory renaming.
- [ ] Recursive directory deletion.
- [ ] File permission enforcement.
- [ ] Improved path normalization and validation.
- [ ] Storage capacity and fragmentation metrics.
- [ ] Automated unit and integration tests.
- [ ] Cross-platform build configuration using CMake.

## Engineering Concepts

This project provides practical experience with:

- File system internals.
- Operating system fundamentals.
- Linked storage allocation.
- Memory and storage management.
- Hierarchical data organization.
- Object-oriented software design.
- Standard C++ data structures.

---

## Author

**Juan Pablo Archila Amaya**  
Software Engineer

[![GitHub](https://img.shields.io/badge/GitHub-JuanArchila13-181717?style=flat-square&logo=github)](https://github.com/JuanArchila13)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/juan-pablo-archila-amaya)
[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-2563EB?style=flat-square)](https://juanarchila13.github.io/portfolio)

---

<div align="center">

Developed as an academic exploration of file system internals
and storage management using C++.

</div>
