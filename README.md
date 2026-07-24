# Calculadora em Python EBAC

## Descrição

Este projeto consiste em uma calculadora desenvolvida em **Python**, acompanhada de um **script Bash (.sh)** responsável por iniciar a aplicação de forma simples em sistemas Linux.

A calculadora permite realizar operações matemáticas básicas e algumas operações adicionais por meio de um menu interativo no terminal.

---

# Arquivos do Projeto

* **CalculadoraPython.py** → Código-fonte da calculadora.
* **calculadoraebac.sh** → Script Bash utilizado para iniciar a calculadora automaticamente.

---

# Funcionalidades

A calculadora oferece as seguintes operações:

* Soma
* Subtração
* Multiplicação
* Divisão
* Potência
* Raiz Quadrada
* Porcentagem
* Resto da Divisão
* Divisão Inteira

Além disso:

* Validação de entradas numéricas;
* Tratamento para divisão por zero;
* Tratamento para raiz quadrada de números negativos;
* Menu interativo que permanece em execução até que o usuário escolha a opção de sair.

---

# Requisitos

É necessário possuir:

* Python 3 instalado;
* Sistema Linux, macOS ou Windows com terminal compatível.

Para verificar se o Python está instalado:

```bash
python3 --version
```

---

# Como executar o arquivo Python

Abra um terminal na pasta do projeto e execute:

```bash
python3 CalculadoraPython.py
```

Após a execução será exibido o menu da calculadora.

---

# Como executar o arquivo Bash (.sh)

O arquivo **calculadoraebac.sh** automatiza a abertura da calculadora em Python.

### 1. Dar permissão de execução

```bash
chmod +x calculadoraebac.sh
```

### 2. Executar o script

```bash
./calculadoraebac.sh
```

O script exibirá uma mensagem informando o início da aplicação e executará automaticamente o arquivo **CalculadoraPython.py** utilizando o comando:

```bash
python3 CalculadoraPython.py
```

---

# Explicação do código Python

O arquivo **CalculadoraPython.py** foi desenvolvido utilizando estruturas básicas da linguagem Python.

## Importação

O módulo `math` é utilizado para calcular a raiz quadrada.

```python
import math
```

## Menu

Foi criada uma função responsável por exibir todas as opções disponíveis ao usuário.

## Loop principal

O programa permanece em execução utilizando um laço `while True`, encerrando apenas quando o usuário seleciona a opção **0**.

## Entrada de dados

O usuário informa a operação desejada e os valores necessários para o cálculo.

## Estruturas condicionais

As operações são executadas utilizando comandos `if`, `elif` e `else`, identificando qual cálculo deve ser realizado.

## Tratamento de erros

O programa utiliza:

* `try`
* `except ValueError`

para impedir que entradas inválidas provoquem o encerramento da aplicação.

Também existem verificações para:

* divisão por zero;
* raiz quadrada de números negativos.

---

# Exemplo de utilização

```
===================================
      CALCULADORA PYTHON
===================================
1 - Soma
2 - Subtração
3 - Multiplicação
4 - Divisão
5 - Potência
6 - Raiz Quadrada
7 - Porcentagem
8 - Resto da Divisão
9 - Divisão Inteira
0 - Sair
===================================

Escolha uma opção: 1

Primeiro número: 10
Segundo número: 20

Resultado: 30
```

---

