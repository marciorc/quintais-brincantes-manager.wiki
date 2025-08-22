# Wiki do Projeto Quintais Brincantes Manager

## Introdução

Este documento serve como uma wiki abrangente para o projeto "Quintais Brincantes Manager", um sistema de gestão para espaços recreativos infantis. Ele detalha a arquitetura, tecnologias utilizadas, configuração do ambiente de desenvolvimento, funcionalidades e, crucialmente, cenários de testes para o painel administrativo construído com AdminJS.

## Visão Geral do Projeto

O "Quintais Brincantes Manager" é composto por um backend em Node.js/Express.js com Prisma para ORM e AdminJS para o painel administrativo, e um frontend em Next.js/React. O sistema gerencia informações de crianças, responsáveis, turmas e administradores, oferecendo uma solução completa para a gestão de quintais brincantes.

### Tecnologias Utilizadas

*   **Backend**: Node.js, Express.js, Prisma (PostgreSQL), AdminJS, JWT, bcryptjs.
*   **Frontend**: Next.js, React, Axios, js-cookie.
*   **Banco de Dados**: PostgreSQL.

### Estrutura do Projeto

```
quintais-brincantes-manager/
├── apps/
│   ├── api/                      # Backend API
│   │   ├── controllers/          # Controladores
│   │   ├── routes/               # Rotas da API
│   │   ├── services/             # Serviços
│   │   └── src/
│   │       ├── adminjs/          # Configuração AdminJS
│   │       │   ├── actions/      # Ações customizadas
│   │       │   ├── components/   # Componentes React
│   │       │   └── resources/    # Recursos do AdminJS
│   │       ├── templates/        # Templates HTML
│   │       └── utils/            # Utilitários
│   └── web/                      # Frontend Next.js
│       ├── components/           # Componentes React
│       ├── pages/                # Páginas Next.js
│       └── public/               # Arquivos estáticos
├── prisma/                       # Schema e migrações
├── docker-compose.yml            # Configuração Docker
└── package.json                  # Dependências do projeto
```




## Instalação e Configuração

Para configurar e executar o projeto localmente, siga os passos abaixo:

### Pré-requisitos

Certifique-se de ter os seguintes softwares instalados:

*   Node.js (versão 20)
*   PostgreSQL
*   npm ou yarn

### 1. Clone o repositório

```bash
git clone https://github.com/marciorc/quintais-brincantes-manager.git
cd quintais-brincantes-manager
```

### 2. Instale as dependências

```bash
npm install
cd apps/web && npm install
cd ../..
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```dotenv
# Banco de dados
DATABASE_URL="postgresql://usuario:senha@localhost:5432/quintais_brincantes_manager"

# JWT
JWT_SECRET="sua-chave-secreta-jwt"
# Pode ser gerado com comando: `node -e "console.log(require(\'crypto\').randomBytes(64).toString(\'hex\'))"`

# Superuser AdminJS
SUPERUSER_PASSWORD="senha-do-superuser"

# Portas
PORT=3001
```

### 4. Configure o banco de dados

```bash
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
```

### 5. Inicie o desenvolvimento

```bash
npm run dev
# Ou individualmente:
npm run dev:api    # Apenas API (porta 3001)
npm run dev:web    # Apenas frontend (porta 3000)
```




## Funcionalidades

### Painel Administrativo (AdminJS)

*   **Dashboard customizado** com links rápidos para cadastros.
*   **Gestão completa** de Crianças, Responsáveis, Turmas e Admins.
*   **Interface responsiva** e moderna.

### API REST

*   **Autenticação JWT** para responsáveis.
*   **CRUD completo** para todos os modelos.
*   **Validações** de dados.

### Frontend Web

*   **Interface responsiva** para responsáveis.
*   **Sistema de login** seguro.
*   **Visualização de dados** das crianças.
*   **Navegação intuitiva**.

## Acesso ao Sistema

### Painel Administrativo

*   **URL**: `http://localhost:3001/admin`
*   **Login**:
    *   **Usuário**: `superuser`
    *   **Senha**: Valor definido em `SUPERUSER_PASSWORD` no arquivo `.env`

### Frontend Web

*   **URL**: `http://localhost:3000`
*   **Login**: Use o email e senha do responsável.

## Scripts Disponíveis

```bash
# Desenvolvimento
npm run dev          # Inicia API + frontend
npm run dev:api      # Apenas API
npm run dev:web      # Apenas frontend

# Banco de dados
npm run prisma:generate    # Gera cliente Prisma
npm run prisma:migrate     # Executa migrações
npm run prisma:seed        # Cria superuser admin

# Produção
npm start           # Inicia apenas a API
```

## Docker

Para usar com Docker:

```bash
docker-compose up -d
```


## Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.
