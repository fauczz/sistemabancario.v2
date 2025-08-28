Este é um sistema bancário simples desenvolvido em Python que permite gerenciar clientes, contas correntes e transações financeiras (depósitos e saques). O sistema possui recursos avançados, como:

Limite diário de transações (10 transações por conta)

Limite diário de saques (configurável por conta)

Registro detalhado do extrato com data e hora

Reset automático dos contadores de transações e saques ao mudar de dia

Validação de CPF para criação de contas

Interface de menu interativa via terminal

Funcionalidades

Criar Cliente

Permite cadastrar um novo cliente com nome, CPF, data de nascimento e endereço

Validação de CPF para impedir CPFs inválidos

Criar Conta

Associa uma conta corrente a um cliente existente

Define limite de saque diário (padrão: 3 saques)

Cada conta possui saldo inicial zero e histórico de transações

Depositar

Permite adicionar valores à conta

Registra no histórico com data e hora

Sacar

Permite retirar valores da conta

Limite de saque individual e máximo diário

Bloqueia transações se saldo insuficiente ou limite diário atingido

Registra no histórico com data e hora

Extrato

Mostra todas as transações realizadas

Exibe saldo atual

Indica quantas transações do dia já foram feitas e quanto resta até o limite diário

Listar Contas

Lista todas as contas existentes com agência, número, titular e saldo

Controle diário

Zera automaticamente o contador de saques e transações quando o dia muda

Requisitos

Python 3.8 ou superior

Sistema operacional: Windows, Linux ou macOS
