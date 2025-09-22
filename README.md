# Calculadora - TDD e Testes Unitários com .NET e xUnit

## 📌 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de aplicar **Test-Driven Development (TDD)** e boas práticas de testes unitários utilizando **.NET** e a biblioteca **xUnit**.
A classe `Calculadora` implementa operações matemáticas básicas e mantém um histórico dos últimos resultados, enquanto os testes asseguram que cada método funcione corretamente.

---

## ⚙️ Funcionalidades da Classe Calculadora

A classe `Calculadora` possui os seguintes métodos:

* **`somar(int val1, int val2)`** → retorna a soma entre dois números.
* **`subtrair(int val1, int val2)`** → retorna a subtração entre dois números.
* **`multiplicar(int val1, int val2)`** → retorna a multiplicação entre dois números.
* **`dividir(int val1, int val2)`** → retorna a divisão inteira entre dois números.
* **`historico()`** → retorna uma lista com os **3 últimos resultados** das operações realizadas, junto com a data.

Cada operação realizada é registrada no histórico com o formato:

```
Res: <resultado> - data: <data informada no construtor>
```

---

## 🧪 Testes Unitários

Os testes foram implementados utilizando a biblioteca **xUnit**.
Eles verificam o correto funcionamento de cada método da classe `Calculadora`, incluindo:

* Validação das operações matemáticas básicas.
* Registro dos resultados no histórico.
* Garantia de que apenas os **3 últimos resultados** sejam mantidos.

---

## 🚀 Tecnologias Utilizadas

* [.NET 6+](https://dotnet.microsoft.com/)
* [xUnit](https://xunit.net/)

---

## ▶️ Como Executar o Projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/seu-usuario/calculadora-tdd.git
cd calculadora-tdd
```

### 2. Restaurar dependências

```bash
dotnet restore
```

### 3. Executar os testes

```bash
dotnet test
```

---

## 📂 Estrutura do Projeto

```
📦 testes-tdd-dotnet
 ┣ 📂 NewTalents
 ┃ ┗ 📜 Calculadora.cs
 ┣ 📂 TestNewTalents
 ┃ ┗ 📜 CalculadoraTests.cs
 ┣ 📜 Calculadora.sln
 ┣ 📜 README.md
```

---

## 📖 Conceitos Aplicados

* **TDD (Test-Driven Development)**: escrever os testes antes da implementação.
* **Testes Unitários**: garantir que cada método funcione isoladamente.
* **xUnit**: framework de testes moderno, leve e amplamente usado em projetos .NET.

---

## ✍️ Autor

Projeto desenvolvido para estudos de **TDD e Testes Unitários em .NET**.

---