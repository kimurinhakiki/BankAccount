# BankAccount

Este repositório contém uma aplicação simples de conta bancária conforme especificação do exercício: cadastro de conta, depósito, saque e exibição de dados no console. O foco do projeto é demonstrar princípios básicos de **programação orientada a objetos (POO)** e regras de negócio de uma conta bancária.

## 🔍 Descrição

A aplicação simula o processo de abertura e movimentação de uma conta bancária com as seguintes características:

* É necessário informar o número da conta e o nome do titular para abrir uma conta.
* O valor do depósito inicial é opcional e, se não fornecido, o saldo inicial será zero.
* O número da conta é imutável após a criação.
* O nome do titular pode ser alterado.
* O saldo só aumenta com depósitos e só diminui com saques — cada saque cobra uma taxa fixa de **R$ 5,00**.
* A conta pode ficar com saldo negativo após saques ou pagamento de taxa.

## 🧩 Funcionalidades

* Criar nova conta bancária com ou sem depósito inicial.
* Atualizar nome do titular.
* Realizar depósito.
* Realizar saque com cobrança de taxa fixa.
* Exibir dados atualizados da conta após cada operação.

## 📌 Requisitos

* Ambiente de desenvolvimento compatível com **C#** (Visual Studio ou .NET SDK).
* Terminal / console para execução da aplicação.

## 🛠️ Estrutura do Projeto

O projeto segue uma estrutura simples de classe que representa a conta bancária com métodos encapsulados para:

* Construtores com e sem depósito inicial.
* Encapsulamento de atributos (*saldo*, *titular*, *número de conta*).
* Métodos para depósito e saque que respeitam as regras de negócio.

## ▶️ Como executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/kimurinhakiki/BankAccount.git
   ```
2. Abra a solução no **Visual Studio** ou importe em sua IDE C#.
3. Compile e execute o projeto.
4. Siga as instruções no console para criar contas e testar depósitos e saques.

## 🧪 Exemplos de uso

Após iniciar a aplicação:

1. Informe os dados da conta (número, titular e, opcionalmente, depósito inicial).
2. Realize um depósito — o sistema exibirá o novo saldo.
3. Execute um saque — o sistema desconta o valor do saque mais a taxa de R$ 5,00 e mostra o saldo atualizado.

## 📄 Licença

Este projeto está sob domínio público (ou conforme a licença escolhida pelo autor).
