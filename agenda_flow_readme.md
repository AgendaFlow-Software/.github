# AgendaFlow

## 📌 Visão Geral

**AgendaFlow** é um sistema de agendamento inteligente baseado em **arquitetura de microservices** e **event-driven**, desenvolvido para simular um cenário real de mercado (clínicas, barbearias, oficinas, etc.).

O projeto foi pensado para demonstrar conhecimento prático em **Java, Spring Boot, AWS, mensageria, concorrência, cache distribuído e API Gateway**, com foco em boas práticas arquiteturais.

---

## 🎯 Objetivos do Projeto

- Criar um sistema de agendamento realista e escalável
- Trabalhar comunicação **síncrona e assíncrona**
- Resolver problemas de **concorrência e conflito de horários**
- Aplicar **eventos de domínio** e **idempotência**
- Utilizar tecnologias amplamente usadas no mercado

---

## 🧠 Arquitetura

- Arquitetura de **microservices**
- **API Gateway em duas camadas**:
  - AWS API Gateway (entrada pública)
  - Spring Cloud Gateway (gateway de aplicação)
- Comunicação:
  - REST (síncrona)
  - Eventos via AWS SQS (assíncrona)

### Visão simplificada

```
Frontend (React)
      |
AWS API Gateway
      |
Application Load Balancer (ALB)
      |
Spring Cloud Gateway
      |
------------------------------------------------
| Auth | User | Appointment | Notification |
------------------------------------------------
                     |
                   AWS SQS
```

---

## 🧩 Microservices

### 🔐 Auth Service

Responsável por autenticação e autorização.

- Registro e login
- Emissão e validação de JWT
- Roles básicas

---

### 👤 User Service

Responsável pelos dados do usuário.

- Perfil
- Informações de contato
- Preferências

---

### 📅 Appointment Service (Core)

Responsável pelo fluxo de agendamento.

- Criação de horários
- Reserva temporária
- Confirmação e cancelamento
- Prevenção de conflitos
- Publicação de eventos de domínio

---

### 🔔 Notification Service

Responsável por notificações assíncronas.

- Consumo de eventos via SQS
- Envio de notificações (mock)
- Idempotência e DLQ

---

### 🌐 API Gateway (Aplicação)

- Roteamento de requisições
- Validação de JWT
- Centralização de segurança

---

## 🛠️ Tecnologias Utilizadas

### Backend

- Java 17
- Spring Boot 3.x
- Spring Web
- Spring Security
- Spring Data JPA
- Spring Cloud Gateway
- Spring Cloud AWS

### Dados

- PostgreSQL
- Amazon RDS
- Flyway

### Cache & Concorrência

- Redis
- Amazon ElastiCache
- Lock distribuído

### Mensageria

- AWS SQS
- Dead Letter Queue (DLQ)

### Infraestrutura

- Docker
- Docker Compose
- AWS ECS + Fargate
- AWS API Gateway
- Application Load Balancer (ALB)
- CloudWatch Logs

---

## 🔁 Comunicação Entre Serviços

| Origem      | Destino      | Tipo         |
| ----------- | ------------ | ------------ |
| Frontend    | Backend      | REST         |
| Appointment | User         | REST         |
| Appointment | Notification | Evento (SQS) |

---

## ⚡ Conceitos Técnicos Demonstrados

- Microservices
- API Gateway (Cloud + Application)
- Arquitetura orientada a eventos
- Concorrência e lock distribuído
- Idempotência
- Comunicação síncrona e assíncrona
- Segurança com JWT
- Cloud AWS

---

## ▶️ Executando Localmente

Pré-requisitos:

- Docker
- Docker Compose

```bash
docker-compose up -d
```

Acesse:

- API Gateway: `http://localhost:8080`
- Swagger: `/swagger-ui.html`

---

## 📌 Observações

Este projeto tem foco **educacional e de portfólio**, simulando decisões arquiteturais reais utilizadas em sistemas de produção.

---

## 👨‍💻 Autor

Projeto desenvolvido para estudo de arquitetura backend, microservices e cloud.

---

🚀 **AgendaFlow — Intelligent Appointment Scheduling Platform**

