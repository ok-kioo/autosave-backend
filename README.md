# AutoSave Backend

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)](https://github.com/ok-kioo/autosave-backend)
[![Licença](https://img.shields.io/badge/licença-MIT-blue)](LICENSE)
[![Versão](https://img.shields.io/badge/versão-1.0.0--SNAPSHOT-informational)](https://github.com/ok-kioo/autosave-backend/releases)
[![Contribuições](https://img.shields.io/badge/contribuições-abertas-brightgreen)](CONTRIBUTING.md)

API em Spring Boot para uma newsletter e clube exclusivo voltado a entusiastas de games, com criação de conteúdo, gestão de assinaturas, pagamentos e distribuição diária de notícias.

---

## Sobre

A AutoSave centraliza as operações de uma newsletter gamer em uma API única. O projeto atende editores, revisores, administradores e assinantes, integrando o fluxo editorial, a cobrança recorrente e a entrega de e-mails.

- O que faz: gerencia usuários, planos, contratos, conteúdos, campanhas, pagamentos e interações dos leitores;
- Para quem foi desenvolvido: para a equipe responsável pela operação da newsletter AutoSave e para seus assinantes;
- Problema solucionado: integra criação editorial, revisão, cobrança e envio em um único sistema;
- Diferenciais: arquitetura modular orientada a domínio, Transactional Outbox com RabbitMQ, autenticação JWT por papéis, persistência em grafos com Neo4j e integrações com Mercado Pago e Amazon SES.

## Demonstração

Não há ambiente público configurado neste repositório. Após executar a aplicação localmente, os recursos estarão disponíveis em:

- API: `http://localhost:8080`
- Swagger: `http://localhost:8080/swagger-ui/index.html`

### Capturas de tela

Capturas de tela podem ser adicionadas quando estiverem disponíveis.

## Funcionalidades

- [x] Autenticação JWT e autorização por papéis;
- [x] Gestão de usuários, planos de assinatura e contratos;
- [x] Gestão de conteúdos e campanhas de e-mail;
- [x] Fluxo de revisão e aprovação de campanhas;
- [x] Registro de visualizações, curtidas e comentários em Neo4j;
- [x] Pagamentos por cartão e Pix via Mercado Pago;
- [x] Webhook para eventos de pagamento;
- [x] Envio de e-mails transacionais e campanhas via Amazon SES;
- [x] Transactional Outbox para publicação confiável de eventos;
- [x] Cache com Redis e rate limiting com Bucket4j;
- [x] Migrações com Flyway e Neo4j Migrations;
- [x] Documentação OpenAPI/Swagger.

## Tecnologias

### Back-end

- Java 23;
- Spring Boot 3.5.4;
- Spring Web, Security, Data JPA, Data Redis e Data Neo4j;
- Spring AMQP com RabbitMQ;
- JJWT, Bucket4j e Springdoc OpenAPI;
- AWS SDK para Amazon SES;
- SDK do Mercado Pago.

### Banco de dados

- PostgreSQL;
- Neo4j;
- Redis.

### Ferramentas e infraestrutura

- Maven Wrapper;
- Docker e Docker Compose;
- Git e GitHub Actions;
- SonarCloud;
- Flyway e Neo4j Migrations.

## Pré-requisitos

- [Git](https://git-scm.com/);
- [JDK 23](https://jdk.java.net/23/);
- [Docker](https://www.docker.com/) e Docker Compose;
- Maven `>= 3.9`, opcionalmente substituído pelo Maven Wrapper.

Verifique a instalação:

```bash
git --version
java --version
./mvnw --version
docker --version
```

## Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/ok-kioo/autosave-backend.git
cd autosave-backend
```

### 2. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Preencha o arquivo `.env` conforme a [Configuração](#configuração).

### 3. Suba a infraestrutura

```bash
docker compose -f docker-compose-dev.yaml up -d
```

### 4. Execute a aplicação

```bash
./mvnw spring-boot:run
```

A API estará disponível em `http://localhost:8080`. Flyway e Neo4j Migrations aplicam as migrações automaticamente durante a inicialização.

## Configuração

Configure no arquivo `.env` as credenciais e conexões necessárias:

```env
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_URL=

REDIS_HOST=
REDIS_PORT=
REDIS_PASSWORD=

NEO4J_USER=
NEO4J_PASSWORD=
NEO4J_URI=

JWT_TOKEN_SECRET=
JWT_TOKEN_EXPIRATION=

RABBITMQ_HOST=
RABBITMQ_PORT=
RABBITMQ_USER=
RABBITMQ_PASSWORD=
RABBITMQ_USERNAME=

SMTP_MAIL=
AWS_REGION=

MP_ACCESS_TOKEN=
MP_PUBLIC_KEY=
MP_USER_ID=
MP_USER_LOGIN=
MP_PASSWORD=

BACKEND_URL=
FRONTEND_URL=
```

O arquivo `.env.example` contém os nomes das variáveis utilizadas pelo projeto. Nunca compartilhe credenciais, tokens ou arquivos `.env` em repositórios públicos.

## Testes

Execute os testes unitários:

```bash
./mvnw test
```

Gere o pacote executando a suíte de testes:

```bash
./mvnw clean install
```

A esteira de CI executa build e testes em pushes e pull requests da branch `development` e realiza análise no SonarCloud.

## Docker

Inicie os serviços de infraestrutura:

```bash
docker compose -f docker-compose-dev.yaml up -d
```

Interrompa os serviços:

```bash
docker compose -f docker-compose-dev.yaml down
```

O Docker Compose disponibiliza PostgreSQL, Neo4j, Redis e RabbitMQ. A aplicação Spring Boot deve ser executada separadamente com o Maven Wrapper.

## Estrutura do Projeto

```text
autosave-backend/
├── src/
│   ├── main/
│   │   ├── java/com/signature/autosave/
│   │   │   ├── controller/
│   │   │   ├── infra/
│   │   │   └── modules/
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── db/
│   │       └── templates/
│   └── test/java/com/signature/autosave/
├── .github/workflows/
├── .env.example
├── docker-compose-dev.yaml
├── pom.xml
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

Os módulos de domínio são organizados em entidades, enums, repositórios, DTOs e serviços. Os principais módulos são autenticação, usuários, contratos, e-mail, outbox, pagamento e assinaturas.

## Contribuição

Contribuições são bem-vindas. Antes de contribuir, consulte [CONTRIBUTING.md](CONTRIBUTING.md) para conhecer as diretrizes e os padrões do projeto.

Este projeto utiliza [Conventional Commits](https://www.conventionalcommits.org/) para padronização das mensagens de commit.

Ao contribuir, você concorda que suas contribuições serão disponibilizadas nos termos da licença MIT deste repositório.

## Licença

Este projeto está licenciado sob os termos da [MIT License](LICENSE).

## Suporte

Para reportar um problema ou sugerir uma melhoria, abra uma issue com:

- descrição do problema;
- etapas para reprodução;
- comportamento esperado e comportamento observado;
- logs ou mensagens de erro relevantes;
- sistema operacional e versões do JDK e Docker;
- versão utilizada.

## Contribuidores

<a href="https://github.com/ok-kioo">
  <img width="100" height="100" alt="ok-kioo" src="https://github.com/user-attachments/assets/f7da043e-005d-4c5c-a4ab-75fdec3ed861">
</a>

---

<div align="center">

### AutoSave 

**Seu portal de notícias geek**

<p align="center">
  <a href="https://github.com/ok-kioo/autosave-backend">
    <img src="https://img.shields.io/badge/⭐-Favorite_o_projeto-yellow" alt="Star no projeto">
  </a>
</p>

</div>