# 🚀 Compilador SIMPLES (x86-32 NASM)

Um compilador completo para a linguagem **SIMPLES**, desenvolvido em C, que traduz código fonte para **Assembly NASM 32-bit puro** destinado ao ambiente Linux, utilizando chamadas de sistema (syscalls) diretas via `int 0x80`.

---

## 🛠️ Arquitetura do Projeto

O compilador segue o modelo clássico de múltiplas fases:

1.  **Lexer (`lexer.c`)**: Realiza a análise léxica, convertendo o texto fonte em uma lista de tokens. Suporta 47 tipos diferentes de tokens.
2.  **Parser (`parser.c`)**: Implementa um **Analisador Descendente Recursivo** que valida a gramática da linguagem e constrói a Árvore de Sintaxe Abstrata (AST).
3.  **AST (`ast.c`)**: Define a estrutura da árvore com 16 tipos de nós, representando comandos, expressões e declarações.
4.  **Semantic (`semantic.c`)**: Realiza a verificação de tipos e a validação da tabela de símbolos (ex: variáveis não declaradas).
5.  **Codegen (`codegen.c`)**: O backend que percorre a AST e gera o código **NASM x86-32**. Implementa rotinas robustas de I/O (conversão ASCII <-> Inteiro) e controle de fluxo (if, while, for).
6.  **Main (`main.c`)**: Interface de linha de comando para interagir com o compilador.

---

## 📋 Requisitos

- **Windows**: GCC (MinGW) para compilar o `simplesc.exe`.
- **Docker**: Para montar o assembly gerado e executar o binário Linux resultante.
- **NASM**: (Incluído na imagem Docker).

---

## 🚀 Como Usar

### 1. Compilar o Compilador (No Windows)
Abra o PowerShell na pasta do projeto e execute:
```powershell
make
```
*Isso gerará o executável `simplesc.exe`.*

### 2. Compilar um Programa SIMPLES
Para traduzir um código fonte (`.simples`) para Assembly (`.asm`):
```powershell
.\simplesc.exe compile examples\fatorial.simples output\fatorial.asm
```

### 3. Montar e Executar (Via Docker)
Para transformar o `.asm` em um executável Linux e rodar:
```powershell
# Iniciar o container (mapeando a pasta atual)
docker run --rm -it -v "${PWD}:/app" compilador:latest

# Dentro do container (Linux):
nasm -f elf32 output/fatorial.asm -o output/fatorial.o
ld -m elf_i386 output/fatorial.o -o output/fatorial
./output/fatorial
```

---

## 📚 Funcionalidades Suportadas

- **Tipos de Dados**: Inteiros (`inteiro`).
- **Entrada e Saída**: `leia`, `escreva`, `escreval` (com suporte a números negativos e limpeza de buffer).
- **Estruturas de Controle**:
  - `se ... entao ... senao ... fimse`
  - `enquanto ... faca ... fimenquanto`
  - `para ... de ... ate ... passo ... faca ... fimpara`
- **Operadores**:
  - Aritméticos: `+`, `-`, `*`, `div`
  - Relacionais: `=`, `<>`, `<`, `>`, `<=`, `>=`
  - Lógicos: `e`, `ou`, `nao`
- **Variáveis**: Declaração múltipla em uma única linha (ex: `inteiro a, b, c;`).

---

## 📁 Estrutura de Pastas
- `/src`: Código fonte do compilador em C.
- `/examples`: Exemplos de programas (Fatorial, Fibonacci, Hello).
- `/output`: Arquivos `.asm` e binários gerados.
- `/tests`: Conjunto de testes unitários e de integração.
- `Dockerfile`: Configuração do ambiente de execução Linux.

---

## ✒️ Autor
Desenvolvido por **João Victor** como parte dos estudos de Compiladores.
