# 🛠️ Guia de Instalação e Compilação

Este guia descreve como preparar o ambiente e compilar o projeto em sistemas Unix-like (Linux, macOS ou WSL no Windows).

### 📋 Pré-requisitos
Certifique-se de que tem as seguintes ferramentas instaladas:
* **GCC** (GNU Compiler Collection)
* **Make** (Utilitário de compilação)
* **Valgrind** (Opcional, para testes de memória)

No Ubuntu/Debian, pode instalar tudo com:
```bash
sudo apt update && sudo apt install build-essential valgrind