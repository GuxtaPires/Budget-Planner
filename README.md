<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0d1117,55:35156b,100:813dd1&text=Planejador%20de%20Or%C3%A7amento&fontColor=ffffff&fontSize=40&fontAlignY=40&desc=Desenvolvimento%20Backend%20%7C%20Java%20%7C%20Gest%C3%A3o%20Financeira&descAlignY=62&descSize=16" width="100%" alt="Planejador de Orçamento"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-Backend-813dd1?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/POO-Orienta%C3%A7%C3%A3o_a_Objetos-813dd1?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
  <img src="https://img.shields.io/badge/Console-Application-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
</p>

<p align="center">
  <b>Aplicação desenvolvida em Java para planejamento e controle financeiro pessoal, permitindo gerenciar receitas, despesas, investimentos e saldo em tempo real.</b>
</p>

---

## 📌 Sobre o projeto

O **Planejador de Orçamento (Budget Planner)** é uma aplicação desenvolvida em Java com o objetivo de auxiliar no planejamento e gerenciamento de finanças pessoais.

O sistema permite que o usuário registre entradas (receitas) e saídas (despesas), realize aplicações e resgates de investimentos e acompanhe a atualização do saldo em tempo real por meio de um fluxo simples e intuitivo.

---

## 🎯 Objetivos

- Aplicar conceitos de programação orientada a objetos e modularização em Java.
- Desenvolver funcionalidades práticas para registro e controle de receitas e despesas.
- Implementar operações de movimentação financeira, incluindo aplicação e retirada de investimentos.
- Fornecer cálculo dinâmico e visualização clara do saldo atualizado ao usuário.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| **Java** | Linguagem principal para implementação das regras financeiras e controle de fluxo |
| **Java Standard Library (`java.util.Scanner`)** | Captura de entradas e interação com o usuário via console |

---

## 🏗️ Arquitetura e estrutura

A aplicação separa a interface de execução das regras de movimentação financeira em classes distintas:

- **Ponto de Entrada (`App.java`):** Gerencia o menu interativo no console, captura as escolhas e valores digitados pelo usuário e aciona as operações correspondentes.
- **Regras Financeiras (`Operacoes.java`):** Concentra os métodos responsáveis pelo cálculo de receitas, despesas, aplicações, resgates de investimentos e atualização do saldo.

<pre>
Budget-Planner/
├── src/
│   ├── App.java            # Classe principal com o menu e interação com o usuário
│   └── Operacoes.java      # Classe com a lógica de receitas, despesas, investimentos e saldo
├── bin/
│   ├── App.class           # Bytecode compilado da classe principal
│   └── Operacoes.class     # Bytecode compilado da classe de operações
└── README.md               # Documentação do repositório
</pre>

---

## ⚙️ Pré-requisitos

Para executar o projeto localmente, é necessário ter:

- **Java JDK** (versão 11 ou superior) instalado e configurado nas variáveis de ambiente.
- IDE de desenvolvimento, como **Visual Studio Code** (com *Extension Pack for Java*), **IntelliJ IDEA** ou **Eclipse**.
- Git instalado para clonar o repositório.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

<pre>
git clone https://github.com/GuxtaPires/Budget-Planner.git
</pre>

### 2. Acesse a pasta do projeto

<pre>
cd Budget-Planner
</pre>

### 3. Compile e execute a aplicação

Compile os arquivos fonte e execute a classe principal a partir da pasta `src`:

<pre>
cd src
javac App.java Operacoes.java
java App
</pre>

*(Alternativamente, abra o projeto na sua IDE e execute o método `main` da classe `App`).*

---

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto envolve conceitos fundamentais da programação em Java:

- Separação de responsabilidades entre classes (`App` e `Operacoes`).
- Encapsulamento e manipulação de estado (saldo e valores investidos).
- Estruturas condicionais e de repetição para navegação contínua no menu de opções.
- Manipulação de tipos numéricos (`double`) para operações financeiras.
- Entrada e saída de dados via console com `Scanner`.

---

## 🔮 Possíveis evoluções

- Persistência do histórico de transações e saldos em arquivos (CSV/JSON) ou banco de dados relacional.
- Implementação de simulação de rendimentos ao longo do tempo sobre os valores investidos.
- Categorização de despesas (alimentação, transporte, lazer, etc.) com geração de relatórios resumidos.
- Evolução para interface gráfica (JavaFX) ou API REST com **Spring Boot**.

---

## 👨‍💻 Desenvolvedor

**Gustavo Pires**

Estudante e profissional da área de tecnologia, com interesse em desenvolvimento de software, análise de dados, Business Intelligence e automação de processos.

<p align="left">
  <a href="https://github.com/GuxtaPires">
    <img src="https://img.shields.io/badge/GitHub-813dd1?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/gustavodasilvapires">
    <img src="https://img.shields.io/badge/LinkedIn-813dd1?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Projeto desenvolvido para praticar lógica de programação e organização de código em Java.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:813dd1,55:35156b,100:0d1117&section=footer" width="100%" alt="Footer"/>
</p>
