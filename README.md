# 🚀 Desafio DIO – Primeira Stack com AWS CloudFormation

![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?style=flat) ![IaC](https://img.shields.io/badge/IaC-Infraestrutura%20como%20Código-blue?style=flat) ![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=flat)

Este repositório apresenta a **primeira stack criada com AWS CloudFormation** no contexto do desafio da DIO, com o objetivo de provisionar recursos de forma automatizada e documentar o aprendizado em Infraestrutura como Código (IaC).

---

## 📌 Objetivo

O desafio teve como objetivos:

* Aplicar conceitos de **Infraestrutura como Código (IaC)**.
* Criar uma stack no **CloudFormation** a partir de um arquivo YAML.
* Provisionar automaticamente recursos na AWS (neste caso, uma **fila SQS**).
* Documentar todo o processo e versionar o aprendizado no GitHub.

---

## 🛠️ Tecnologias e Serviços Utilizados

* **AWS CloudFormation** – criação e gerenciamento da stack.
* **Amazon SQS** – fila simples provisionada automaticamente.
* **YAML** – definição do template CloudFormation.

---

## ⚙️ Pré-requisitos

Antes de executar este projeto, você deve possuir:

* Conta ativa na **AWS**.
* Permissões para criar recursos via **CloudFormation**.
* Conhecimento básico de **AWS SQS** e **CloudFormation**.

---

## 📂 Estrutura do Template

Arquivo: `template-sqs.yaml`

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Desafio DIO CloudFormation - Cria uma fila SQS simples'

Parameters:
  QueueName:
    Type: String
    Description: Nome da Fila SQS
    Default: minha-fila-desafio-dio

Resources:
  LabQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Ref QueueName

Outputs:
  QueueURL:
    Value: !Ref LabQueue
    Description: URL da fila SQS criada
  
  QueueNameOut:
    Value: !GetAtt LabQueue.QueueName
    Description: Nome da fila SQS criada
```

---

## 🚀 Passo a Passo

1. Acesse o **Console AWS → CloudFormation → Criar pilha → Com novos recursos (padrão)**.
2. Faça **upload do arquivo de modelo** (`template-sqs.yaml`).
3. Defina o **nome da stack** (ex.: `minha-stack-sqs`) e configure o parâmetro `QueueName` (ex.: `minha-fila-desafio-dio-2025`).
4. Acompanhe a execução na aba **Eventos** até que o status seja `CREATE_COMPLETE`.
5. Valide a criação da fila no **Amazon SQS** e confira os **Outputs** da stack no CloudFormation.

---

## 📸 Evidências

**1. Stack criada no CloudFormation (status `CREATE_COMPLETE`)**

![Stack CREATE_COMPLETE](imagens/recursos.png)

**2. Fila criada no Amazon SQS**

![Lista de filas SQS](imagens/eventos.png)

**3. Saídas (Outputs) da Stack**

![Outputs da Stack](imagens/saida.png)

---

## ✅ Resultados e Aprendizado

Com este desafio foi possível:

* Compreender de forma prática o conceito de **Infraestrutura como Código (IaC)**.
* Criar e gerenciar recursos da AWS de maneira automatizada via **CloudFormation**.
* Documentar e versionar o aprendizado no **GitHub**, tornando-o visível como portfólio.

> Este é o primeiro passo rumo à implementação de stacks mais complexas e avançadas com CloudFormation 🚀




