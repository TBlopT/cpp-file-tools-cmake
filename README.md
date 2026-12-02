# C++ File Tools with CMake

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/build-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

Command-line utilities that read and process files, each built with its own **CMake** project.

| Program | What it does |
|---------|--------------|
| `cripto` | encrypts / decrypts files with **XOR** (password) or **Caesar** cipher |
| `read_DFA` | earlier CLI version of the file encryptor (method, password, encrypt/decrypt) |
| `archivos` | reads a text file given as argument and processes it word by word |
| `rotate` | rewrites a text file rotating its vowels (a→e, e→i, …) |
| `vowels-and-consonants` | classifies the letters of a text into vowels and consonants |

## Build

```bash
cd Tarea/Ejercicio5
cmake -S . -B build
cmake --build build
```

## Context

Lab assignment for *Informática Básica* (2024-25), B.Sc. Computer Engineering, Universidad de La Laguna.
