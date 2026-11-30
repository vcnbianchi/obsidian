/setup-matt-pocock-skills

Configure este repositório do zero para o desenvolvimento do **Back-end do projeto OmniHub**, utilizando uma metodologia rígida de Engenharia de Software conduzida por agentes de IA. **A princípio, este agente construirá exclusivamente o Back-end (API)**, o Front-end e demais clientes consumirão esta API via contrato OpenAPI.

Todo o contexto, visão, arquitetura, requisitos funcionais, requisitos não funcionais, guardrails e decisões em aberto do projeto estão descritos integralmente neste prompt e devem ser persistidos por você nos arquivos de governança e documentação do repositório (ex.: `AGENTS.md`, `GLOSSARY.md`, `docs/adrs/`, `docs/specs/` e demais artefatos do pipeline).
## 1. Contexto, Visão do Produto e Princípios Norteadores

- **Projeto:** **OmniHub**
- **Propósito:** Plataforma centralizada de gestão pessoal, **multiusuário** e sob **soberania de dados**, projetada para reunir o máximo de funções hoje fragmentadas em aplicações separadas, indo de produtividade (tarefas, projetos, agenda, notificações, finanças) até utilitários e mídia pessoal (clima, rádio FM online, indexação e streaming de arquivos de áudio locais, entre outros), além de um futuro **servidor MCP** que permita à IA cruzar informações entre os diferentes módulos ativos do usuário.
- **Módulos Ativáveis e Desativáveis:** pela alta diversidade de recursos que o hub terá ao longo do tempo, toda funcionalidade de domínio deve nascer como um **módulo plugável e passível de ativação/desativação** (por usuário e/ou instância), bloqueando acesso às suas rotas quando desabilitado.
### Princípios Norteadores

1. **Centralização Modular Real:** reunir múltiplas áreas da vida do usuário em um único núcleo de back-end e banco relacional consistente, com módulos independentes que podem ser ligados ou desligados sem impactar o restante do sistema.
2. **Soberania de Dados e Self-Hosted First:** o sistema deve rodar integralmente em infraestrutura própria (máquina local, home server ou NAS via Docker) sem depender de serviços proprietários de nuvem, mantendo portabilidade total para deploy em servidor remoto (VPS ou cloud, como Oracle Cloud Infrastructure - OCI) via variáveis de ambiente.
3. **Monólito Modular Disciplinado (Spring Modulith):** evitar a complexidade operacional de microsserviços distribuídos, mas preservar fronteiras rígidas de domínio verificadas automaticamente em testes.
4. **API Agnóstica de Cliente (Contract-First):** expor contratos RESTful documentados em OpenAPI 3 para atender futuramente Web, servidor MCP, Mobile e CLI/TUI sem acoplamento de apresentação.
5. **Engenharia Orientada a Especificação e Testes:** nenhuma funcionalidade entra em produção sem requisitos claros, contratos tipados, invariantes de domínio formalizadas e testes automatizados.
6. **Simplicidade Operacional:** priorizar topologia mínima de containers (`api` + `db`), consumo de memória ajustado para _self-hosting_ e backups triviais.
## 2. Arquitetura e Stack Tecnológica Obrigatória (Back-end)

|                                    |                                                                 |                                                                                                                                                                                                                      |
| ---------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Camada**                         | **Tecnologia Definida**                                         | **Papel no Sistema**                                                                                                                                                                                                 |
| **Escopo Inicial**                 | **Somente Back-end (API)**                                      | Nenhum código de front-end será criado nesta etapa; a API expõe contrato OpenAPI 3 para futuros clientes                                                                                                             |
| **Runtime / Linguagem**            | **Java 25 (BellSoft Liberica JDK/JRE 25)**                      | Aproveitando recursos modernos da plataforma (Virtual Threads, Records, Pattern Matching)                                                                                                                            |
| **Framework & Arquitetura**        | **Spring Boot + Spring Modulith**                               | **Monólito Modular** com DI, verificação automática de fronteiras (`ApplicationModules.verify()`), eventos de domínio, _outbox_ transacional e base pronta para streaming de áudio, jobs (`@Scheduled`) e WebSockets |
| **Banco de Dados**                 | **PostgreSQL**                                                  | Persistência relacional transacional única para todos os domínios e autenticação                                                                                                                                     |
| **Migrations**                     | **Flyway**                                                      | Migrations SQL versionadas e determinísticas no PostgreSQL                                                                                                                                                           |
| **Autenticação e Autorização**     | **Spring Security** (embutido no PostgreSQL — **sem Keycloak**) | Gestão de usuários, sessões/tokens, e-mail/senha, OAuth2 (Microsoft Graph e Google), **Passkey (WebAuthn nativo)** e **2FA (TOTP)**                                                                                  |
| **Documentação de Contrato**       | **OpenAPI 3 (`springdoc-openapi`)**                             | Geração automática do contrato `openapi.json` / Swagger UI para futuros clientes tipados (Web, MCP, CLI)                                                                                                             |
| **Infraestrutura e Empacotamento** | **Dockerfile (Liberica 25) + Docker Compose (`compose.yml`)**   | Build multi-stage com BellSoft Liberica 25 e topologia enxuta de 2 containers (`api` + `db` PostgreSQL com volume persistente)                                                                                       |
### Estrutura de Fronteiras do Monólito Modular (Spring Modulith)

- **Pacote raiz da aplicação:** cada domínio reside em seu próprio pacote-módulo de primeiro nível (ex.: `modules` ou estrutura padrão do Spring Modulith: `auth`, `registry`; e futuramente `tasks`, `calendar`, `dashboard`, `notifications`, `finances`, `radio`, `audio`, `mcp`).
- **Encapsulamento Estrito:**

    - Apenas a API pública do módulo (pacote raiz do módulo ou pacotes explicitamente expostos via `@NamedInterface`) pode ser acessada por outros módulos.
    - Implementações internas (`internal` subpackages: repositórios, entidades privadas, detalhes de persistência) ficam inacessíveis a outros módulos.
    - A regra de fronteiras é verificada obrigatoriamente em toda execução de testes via `ApplicationModules.of(Application.class).verify()`.
    - Comunicação desacoplada entre módulos ocorre via serviços públicos exportados ou **Application Events** gerenciados pelo Spring Modulith.
- **Pacote `shared` (Infraestrutura Compartilhada):** apenas utilitários transversais, tratamento global de exceções (`ProblemDetail` RFC 7807), configuração base de segurança/OpenAPI e abstrações sem regra de domínio.
### Infraestrutura Self-Hosted First e Portabilidade

- **Topologia padrão (`compose.yml`):** apenas 2 serviços — `api` (imagem multi-stage baseada em **BellSoft Liberica 25**) e `db` (PostgreSQL oficial com volume persistente).
- **Configuração por Ambiente (`.env`):** toda configuração sensível ou específica de ambiente (datasource PostgreSQL, segredos de assinatura/criptografia, URL base pública, credenciais OAuth de Google e Microsoft Graph, fuso horário, parâmetros de JVM e futuros volumes locais de áudio) é injetada via variáveis de ambiente.
- **Zero Vendor Lock-in:** proibida qualquer dependência de serviços proprietários de nuvem.
## 3. Escopo Funcional — Fase 1 (MVP do Back-end)

A princípio, o **MVP (Fase 1)** contempla exclusivamente a espinha dorsal do Back-end em **Java Liberica 25 + Spring Boot**, a fundação do **Module Registry** (módulos ativáveis/desativáveis) e o módulo completo de **Autenticação e Multiusuário**.

Todos os demais módulos de domínio (tarefas, agenda, dashboard, notificações, finanças, clima, rádio FM online, indexação/streaming de áudio local) e o **servidor MCP** (seja via Spring AI MCP Server ou cliente separado) serão especificados e planejados em tarefas posteriores, sem implementação nesta fase.
### 1. Autenticação e Multiusuário (`auth` via Spring Security + PostgreSQL)

- **Métodos de Login Habilitados (sem Keycloak):**
    - **E-mail e senha** (hashing seguro com Argon2 ou BCrypt)
    - **Microsoft** (OAuth2 / Microsoft Graph)
    - **Google** (OAuth2)
    - **Passkey** (WebAuthn nativo do Spring Security)
    - **2FA** (TOTP + códigos de recuperação)
- **Suporte Multiusuário Nativo:** toda entidade de domínio do sistema pertence explicitamente a um usuário (`user_id`), garantindo isolamento completo de dados entre contas desde o início.
- **Proteção** _**Deny-by-Default**_**:** cadeia de filtros do Spring Security bloqueando todas as rotas por padrão (liberando explicitamente apenas endpoints públicos de autenticação/healthcheck) e validação obrigatória de propriedade do recurso (_ownership check_).
- **Fundação para Integrações (Google e Microsoft Graph):** persistência segura (criptografada em repouso) de contas vinculadas e tokens/escopos OAuth para suportar integrações futuras sem retrabalho.
### 2. Fundação do Module Registry (Módulos Ativáveis/Desativáveis)

- Arquitetura base para registro declarativo de módulos (identificador, metadados, estado de ativação por usuário e/ou instância).
- Mecanismo de guarda (ex.: anotação customizada `@RequiresModule("...")` + interceptor/filter ou Spring Security authorization) que rejeita requisições a endpoints pertencentes a módulos desativados.
- Endpoint de consulta de módulos ativos para que futuros clientes (como o Front-end React + Vite e o servidor MCP) saibam dinamicamente quais funcionalidades estão habilitadas.
## 4. Requisitos Não Funcionais (RNFs)

- **Segurança e Privacidade:** _deny-by-default_ no Spring Security; queries obrigatoriamente escopadas por `user_id`; tokens OAuth externos e segredos 2FA criptografados em repouso; credenciais exclusivamente via variáveis de ambiente (`.env`), nunca hardcoded ou versionadas.
- **Pirâmide de Testes Automatizados:**
    - **Testes Unitários (JUnit 5):** obrigatórios para regras puras de domínio, validações, regras de 2FA/Passkey e lógica do _Module Registry_.
    - **Testes de Arquitetura (Spring Modulith):** `ApplicationModules.verify()` obrigatório na suíte para impedir qualquer violação de fronteira entre módulos.
    - **Testes de Integração (Testcontainers + PostgreSQL real):** validando migrations Flyway, persistência, fluxos de autenticação (e-mail/senha, OAuth2, Passkey, 2FA), bloqueio de módulos desativados e isolamento multiusuário.
- **Integridade de Dados e Contratos:** migrations Flyway versionadas e determinísticas; validação estrita de entrada com Jakarta Validation (`@Valid`); respostas de erro padronizadas em **RFC 7807 (`ProblemDetail`)**; especificação OpenAPI 3 sempre sincronizada com os endpoints.
- **Desempenho e Footprint Self-Hosted:** tuning consciente da JVM (Liberica 25) para rodar com baixo consumo de RAM em hardware doméstico/NAS ou instâncias gratuitas/básicas (ex.: OCI), com _Virtual Threads_ habilitadas.
- **Manutenibilidade Verificável:** formatação e análise estática automatizadas no build, build reproduzível e código limpo, modular e idiomático em Java 25.
- **Portabilidade e Backup:** subida reproduzível via `docker compose up` (`compose.yml`), volume persistente isolado para o serviço `db` e backup/restore simples via `pg_dump` / `pg_restore`.
## 5. Metodologia e Guardrails Inegociáveis para os Agentes

1. **Seguir o Pipeline Sequencial:** respeitar rigorosamente o fluxo `setup-matt-pocock-skills` → `grill-with-docs` (`GLOSSARY.md` + ADRs) → `to-spec` → `to-tickets` → `implement` / `tdd`. Não pular etapas e não escrever código de funcionalidades antes de fechar ADRs e especificações.
2. **Escopo Estrito de Back-end:** não criar projetos, pastas ou dependências de front-end (Node/React/Vite) nesta fase. Focar 100% na API em Java Liberica 25 + Spring Boot.
3. **Isolamento Estrito de Módulos (Spring Modulith):** nunca violar fronteiras de pacotes internos (`internal`) entre módulos e nunca acessar tabelas/repositórios de outro domínio diretamente; toda verificação de fronteiras deve passar no `ApplicationModules.verify()`.
4. **TDD Obrigatório em Invariantes Críticas:** nenhuma regra crítica (autenticação, 2FA/Passkey, proteção _deny-by-default_, isolamento por `user_id`, bloqueio de módulos desativados e futuras invariantes de domínio) pode ser implementada sem testes automatizados comprovando tanto o caminho feliz quanto tentativas de violação.
5. **Governança por ADRs e Glossário:** tratar os arquivos de governança do repositório, o `GLOSSARY.md` e os ADRs como contratos vinculantes. Qualquer alteração de stack, contrato ou fronteira arquitetural exige registro prévio em ADR.
6. **Idioma e Padronização:** manter a documentação de domínio (`GLOSSARY.md`, ADRs, especificações) em **Inglês (EUA)**, com identificadores de código Java em inglês padronizado e linguagem ubíqua consistente.
## 6. Backlog de ADRs Pendentes para Mapear no Repositório

Com o escopo inicial restrito ao Back-end e a stack base fechada (**Java Liberica 25 + Spring Boot + Spring Modulith + PostgreSQL + Flyway + Spring Security e-mail/senha, Microsoft, Google, Passkey, 2FA + OpenAPI 3 + Docker `compose.yml`**), registre os 3 ADRs pendentes do MVP para serem refinados na próxima etapa (`grill-with-docs`), **sem decidir unilateralmente agora**:

- **ADR-001 (Crítica — Pré-MVP):** Ferramentas de Build, Persistência e Qualidade no ecossistema Java 25 — escolha entre **Gradle (Kotlin DSL)** vs. **Maven**, camada de persistência (**Spring Data JPA** vs. **Spring Data JDBC** vs. **jOOQ**), versão exata do Spring Boot compatível com Liberica 25 e padronização de formatação/lint (ex.: Spotless + Checkstyle/ErrorProne).
- **ADR-002 (Crítica — MVP):** Arquitetura detalhada de Autenticação com **Spring Security + PostgreSQL** — estratégia de sessão/token para suportar SPA web futura e futuros clientes (sessão _stateful_ via cookie `HttpOnly` + CSRF vs. JWT/opaque tokens), integração de e-mail/senha, Microsoft Graph, Google, Passkey (WebAuthn) e 2FA (TOTP), criptografia de tokens OAuth em repouso e padrão de _ownership check_.
- **ADR-003 (Alta — MVP):** Contrato arquitetural do **Module Registry (Módulos Ativáveis/Desativáveis)** — formato do registro/manifesto de módulos, granularidade de ativação (por instância, por usuário ou ambos), comportamento de autorização quando um módulo está desativado e contrato do endpoint de descoberta para futuros clientes (Web e MCP).

_(Decisões arquiteturais de módulos futuros — como tarefas, agenda, indexação/streaming de áudio local, rádio FM, finanças e o servidor MCP — serão registradas em novos ADRs apenas quando cada módulo entrar no ciclo de planejamento.)_

## 7. Saída Esperada Deste Setup Inicial

Execute o `/setup-matt-pocock-skills` incorporando integralmente todo o contexto deste prompt para:

1. Criar e configurar os arquivos de instrução/governança dos agentes no repositório (ex.: `AGENTS.md` e configurações das _skills_) consolidando a visão do produto, o escopo exclusivo de **Back-end**, a stack fechada (**Java Liberica 25 + Spring Boot + Spring Modulith + PostgreSQL + Flyway + Spring Security e-mail/senha, Microsoft, Google, Passkey, 2FA + OpenAPI 3 + Docker `compose.yml`**), o conceito de módulos ativáveis/desativáveis, os RNFs e os guardrails acima — de forma 100% autocontida.
2. Estruturar os diretórios de documentação (`docs/adrs/`, `docs/specs/`, `GLOSSARY.md`) com o vocabulário inicial e o backlog mapeado com os 3 ADRs do MVP (`ADR-001` a `ADR-003`).
3. **Não** gerar código de aplicação nem decidir os ADRs em aberto nesta etapa ao concluir o setup, apresente um resumo do que foi configurado e indique que estamos prontos para iniciar a sessão de `grill-with-docs` começando pelos **ADR-001**, **ADR-002** e **ADR-003**.