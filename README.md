# 📱 Leadly — Aplicativo de CRM Mobile

## 📘 Sobre o Projeto
O **Leadly** é um aplicativo de **CRM (Customer Relationship Management)** desenvolvido para ajudar pequenas e médias empresas a **gerenciar leads, acompanhar vendas e fortalecer o relacionamento com clientes** em tempo real, através de uma interface mobile simples e intuitiva.

O projeto foi desenvolvido como parte da disciplina **Práticas Extensionistas IV**, com o objetivo de aplicar conceitos de arquitetura de software, DevOps e implantação em nuvem.

## 👥 Equipe
- João Eduardo Panissa

## 🏗️ Estrutura do Projeto
/leadly
├── app/                    # Código do aplicativo mobile (Flutter)
├── api/                    # Backend Node.js / Express
├── database/               # Banco de dados PostgreSQL
├── docs/                   # Diagramas e documentação
├── README.md
└── .github/workflows/      # Pipeline CI/CD (GitHub Actions)

## ⚙️ Tecnologias Utilizadas
- **Frontend (Mobile):** Flutter / Dart  
- **Backend (API REST):** Node.js + Express  
- **Banco de Dados:** PostgreSQL  
- **Autenticação:** JWT  
- **Hospedagem:** Render (Cloud)  
- **Controle de Versão:** GitHub  
- **CI/CD:** GitHub Actions  

## ☁️ Infraestrutura em Nuvem
**Plataforma escolhida:** Render Cloud

**Motivos da escolha:**
- Oferece deploy gratuito para backends Node.js e bancos PostgreSQL.
- Integração direta com GitHub, facilitando automação CI/CD.
- Interface simples e ideal para projetos acadêmicos.
- SSL gratuito e monitoração básica.

**Ativação de usuários e estrutura:**
- Acesso colaborativo via GitHub.
- Deploy automático via webhook Render.
- Estrutura:
  - 1 container Node.js (API)
  - 1 instância PostgreSQL
  - 1 pipeline GitHub Actions

Diagramas do Projeto
A seguir estão os diagramas que representam a arquitetura do sistema Leadly.
🔹 Diagrama UML de Pacotes
Representa a arquitetura lógica do sistema dividida em camadas principais.
+----------------------------------------------------+
|                    Leadly App (Flutter)            |
|----------------------------------------------------|
| - LoginScreen                                      |
| - DashboardScreen                                  |
| - LeadDetailScreen                                 |
| - CreateLeadScreen                                 |
+----------------------------------------------------+
                 |
                 v
+----------------------------------------------------+
|            Services (Data & API Layer)             |
|----------------------------------------------------|
| - AuthService                                      |
| - LeadService                                      |
| - NotificationService                              |
+----------------------------------------------------+
                 |
                 v
+----------------------------------------------------+
|                API (Node.js / Express)             |
|----------------------------------------------------|
| - Controllers (LeadController, UserController)     |
| - Middleware (Auth, Validation)                    |
| - Routes                                           |
| - Services (LeadLogic, ReportGenerator)            |
+----------------------------------------------------+
                 |
                 v
+----------------------------------------------------+
|                Database (PostgreSQL)               |
|----------------------------------------------------|
| - Tables: users, leads, activities, comments       |
+----------------------------------------------------+

🌐 Diagrama de Arquitetura de Implantação
+-------------------+
|  Usuário Mobile   |
| (App Flutter)     |
+---------+---------+
          |
          | HTTPS
          v
+-----------------------+
| Render Cloud          |
|  Node.js API          |
|  Container            |
+---------+-------------+
          |
          | TCP/IP
          v
+-----------------------+
| Render PostgreSQL DB  |
| Banco de Dados        |
+-----------------------+

⚙️ Diagrama de Arquitetura DevOps (CI/CD)
[Desenvolvedor]
       |
       | Commit e Push
       v
[GitHub Repository]
       |
       | Trigger Workflow
       v
[GitHub Actions]
   - Testes
   - Build
   - Deploy
       |
       v
[Render Cloud]
   - API Atualizada
   - Banco Persistente
