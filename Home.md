# Wiki do Projeto Quintais Brincantes Manager

Esta wiki serve como um guia abrangente para o projeto Quintais Brincantes Manager, detalhando sua arquitetura, funcionalidades, e instruções para desenvolvimento e manutenção. O objetivo é fornecer uma fonte centralizada de informação para desenvolvedores e usuários.

## 1. Visão Geral do Projeto

O Quintais Brincantes Manager é um sistema web desenvolvido para gerenciar atividades e informações relacionadas a espaços de recreação infantil, conhecidos como "Quintais Brincantes". Ele oferece funcionalidades para o cadastro e controle de crianças, seus responsáveis, organização em turmas e administração do sistema, que é realizada diretamente via API.

### 1.1. Arquitetura

O projeto adota uma arquitetura de microsserviços com dois componentes principais:

- **Backend (API)**: Desenvolvido em Node.js com Express.js, responsável pela lógica de negócio, persistência de dados e autenticação.
- **Frontend (Web)**: Construído com Next.js e React, provendo a interface de usuário para responsáveis e, possivelmente, uma interface administrativa customizada (não baseada em AdminJS).

### 1.2. Tecnologias Chave

- **Node.js**: Ambiente de execução JavaScript para o backend.
- **Express.js**: Framework web para a construção da API RESTful.
- **Prisma**: ORM para PostgreSQL, facilitando a interação com o banco de dados.
- **Next.js**: Framework React para o desenvolvimento do frontend, com recursos de SSR e geração estática.
- **React**: Biblioteca JavaScript para a construção da interface de usuário.
- **PostgreSQL**: Banco de dados relacional para armazenamento de dados.

## 2. Documentação da API

A API do Quintais Brincantes Manager é o coração do sistema, expondo endpoints para todas as operações de gerenciamento de dados. A documentação detalhada de cada endpoint, incluindo métodos HTTP, URLs, parâmetros de requisição e respostas esperadas, pode ser encontrada através do Swagger/OpenAPI, que é gerado automaticamente a partir dos comentários JSDoc nas rotas.

### 2.1. Endpoints Principais

A API é dividida em módulos, cada um com seu conjunto de rotas:

- **Administradores (`/api/admins`)**:
  - `GET /api/admins`: Lista todos os administradores.
  - `GET /api/admins/statistics`: Estatísticas de administradores.
  - `GET /api/admins/dashboard`: Dados para o dashboard administrativo.
  - `GET /api/admins/{id}`: Busca administrador por ID.
  - `POST /api/admins`: Cria um novo administrador.
  - `POST /api/admins/authenticate`: Autentica um administrador.
  - `POST /api/admins/{id}/change-password`: Altera a senha de um administrador.
  - `PUT /api/admins/{id}`: Atualiza um administrador existente.
  - `DELETE /api/admins/{id}`: Remove um administrador.

- **Crianças (`/api/criancas`)**:
  - `GET /api/criancas`: Lista todas as crianças.
  - `GET /api/criancas/statistics`: Estatísticas de crianças.
  - `GET /api/criancas/sem-turma`: Lista crianças sem turma.
  - `GET /api/criancas/responsavel/{responsavelId}`: Busca crianças por responsável.
  - `GET /api/criancas/turma/{turmaId}`: Busca crianças por turma.
  - `GET /api/criancas/{id}`: Busca criança por ID.
  - `POST /api/criancas`: Cria uma nova criança.
  - `POST /api/criancas/update-turma-multiple`: Atualiza a turma de múltiplas crianças.
  - `PUT /api/criancas/{id}`: Atualiza uma criança existente.
  - `DELETE /api/criancas/{id}`: Remove uma criança.

- **Responsáveis (`/api/responsaveis`)**:
  - `GET /api/responsaveis`: Lista todos os responsáveis.
  - `GET /api/responsaveis/statistics`: Estatísticas de responsáveis.
  - `GET /api/responsaveis/{id}`: Busca responsável por ID.
  - `GET /api/responsaveis/{id}/criancas`: Busca crianças de um responsável.
  - `POST /api/responsaveis`: Cria um novo responsável.
  - `POST /api/responsaveis/authenticate`: Autentica um responsável.
  - `PUT /api/responsaveis/{id}`: Atualiza um responsável existente.
  - `DELETE /api/responsaveis/{id}`: Remove um responsável.

- **Turmas (`/api/turmas`)**:
  - `GET /api/turmas`: Lista todas as turmas.
  - `GET /api/turmas/statistics`: Estatísticas de turmas.
  - `GET /api/turmas/vazias`: Lista turmas vazias.
  - `GET /api/turmas/{id}`: Busca turma por ID.
  - `GET /api/turmas/{id}/criancas`: Busca crianças de uma turma.
  - `POST /api/turmas`: Cria uma nova turma.
  - `POST /api/turmas/{id}/add-criancas`: Adiciona crianças a uma turma.
  - `POST /api/turmas/{id}/remove-criancas`: Remove crianças de uma turma.
  - `PUT /api/turmas/{id}`: Atualiza uma turma existente.
  - `DELETE /api/turmas/{id}`: Remove uma turma.

### 2.2. Acesso à Documentação Interativa

Durante o desenvolvimento, a documentação interativa da API (Swagger UI) pode ser acessada em `http://localhost:3001/api-docs` após iniciar o servidor backend.

## 3. Frontend Web

O frontend é a interface de usuário para os responsáveis e, possivelmente, uma interface administrativa customizada. Ele é construído com Next.js, oferecendo uma experiência de usuário rápida e responsiva.

### 3.1. Páginas Principais

- **Página Inicial**: `http://localhost:3000`
- **Página de Login para Responsáveis**: `http://localhost:3000/login` (exemplo, verificar rota real no código do frontend)
- **Páginas Administrativas**: (A serem desenvolvidas ou acessadas via API diretamente)

### 3.2. Componentes Reutilizáveis

O projeto utiliza uma abordagem baseada em componentes React para construir a interface, promovendo a reutilização de código e a manutenibilidade.

## 4. Banco de Dados (PostgreSQL)

O PostgreSQL é o sistema de gerenciamento de banco de dados utilizado. O Prisma ORM facilita a definição do schema, a execução de migrações e a interação com o banco de dados a partir do código Node.js.

### 4.1. Schema do Banco de Dados

O schema do banco de dados é definido no arquivo `prisma/schema.prisma`. Ele inclui os modelos para Administradores, Crianças, Responsáveis e Turmas, e as relações entre eles.

### 4.2. Migrações

As migrações do Prisma permitem gerenciar as alterações no schema do banco de dados de forma controlada. Novas migrações podem ser criadas e aplicadas para atualizar a estrutura do banco de dados.

## 5. Instalação e Execução

Para instruções detalhadas sobre como configurar o ambiente de desenvolvimento, instalar dependências, configurar variáveis de ambiente e iniciar o projeto, consulte a seção "Instalação e Configuração" no `README.md` principal do repositório.

## 6. Contribuição

Para contribuir com o projeto, siga as diretrizes de código e o fluxo de trabalho de Git. Certifique-se de criar branches para novas funcionalidades ou correções de bugs e submeter Pull Requests para revisão.


