# Cenários de Testes para a API Quintais Brincantes Manager

Este documento descreve cenários de testes para a API do projeto Quintais Brincantes Manager, cobrindo as principais funcionalidades de cada módulo (Administradores, Crianças, Responsáveis e Turmas). Os testes devem verificar a correta operação dos endpoints, a validação de dados, o tratamento de erros e a segurança.

## 1. Cenários de Teste para Administradores (`/api/admins`)

### 1.1. Listar Administradores
- **Cenário**: Listar todos os administradores sem filtros.
  - **Método**: `GET`
  - **Endpoint**: `/api/admins`
  - **Resultado Esperado**: Status 200 OK, lista de administradores (pode ser vazia).
- **Cenário**: Listar administradores com paginação (page=1, limit=5).
  - **Método**: `GET`
  - **Endpoint**: `/api/admins?page=1&limit=5`
  - **Resultado Esperado**: Status 200 OK, lista de até 5 administradores e informações de paginação.
- **Cenário**: Listar administradores com busca por nome/usuário.
  - **Método**: `GET`
  - **Endpoint**: `/api/admins?search=nome_do_admin`
  - **Resultado Esperado**: Status 200 OK, lista de administradores que correspondem ao termo de busca.

### 1.2. Criar Administrador
- **Cenário**: Criar um novo administrador com dados válidos.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins`
  - **Payload**: `{ "nome": "Novo Admin", "usuario": "novo.admin", "senha": "senhaSegura123" }`
  - **Resultado Esperado**: Status 201 Created, o novo administrador é retornado.
- **Cenário**: Tentar criar administrador com usuário já existente.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins`
  - **Payload**: `{ "nome": "Admin Duplicado", "usuario": "usuario_existente", "senha": "senha123" }`
  - **Resultado Esperado**: Status 409 Conflict.
- **Cenário**: Tentar criar administrador com dados inválidos (ex: senha muito curta).
  - **Método**: `POST`
  - **Endpoint**: `/api/admins`
  - **Payload**: `{ "nome": "Admin Invalido", "usuario": "admin.invalido", "senha": "123" }`
  - **Resultado Esperado**: Status 400 Bad Request.

### 1.3. Autenticar Administrador
- **Cenário**: Autenticar com credenciais válidas.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins/authenticate`
  - **Payload**: `{ "usuario": "superuser", "senha": "senha-do-superuser" }`
  - **Resultado Esperado**: Status 200 OK, token JWT e dados do administrador.
- **Cenário**: Autenticar com credenciais inválidas.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins/authenticate`
  - **Payload**: `{ "usuario": "superuser", "senha": "senha_incorreta" }`
  - **Resultado Esperado**: Status 401 Unauthorized.

### 1.4. Buscar Administrador por ID
- **Cenário**: Buscar administrador por ID existente.
  - **Método**: `GET`
  - **Endpoint**: `/api/admins/{id_do_admin}`
  - **Resultado Esperado**: Status 200 OK, dados do administrador.
- **Cenário**: Buscar administrador por ID inexistente.
  - **Método**: `GET`
  - **Endpoint**: `/api/admins/9999`
  - **Resultado Esperado**: Status 404 Not Found.

### 1.5. Atualizar Administrador
- **Cenário**: Atualizar nome de administrador existente.
  - **Método**: `PUT`
  - **Endpoint**: `/api/admins/{id_do_admin}`
  - **Payload**: `{ "nome": "Admin Atualizado" }`
  - **Resultado Esperado**: Status 200 OK, administrador com nome atualizado.
- **Cenário**: Tentar atualizar administrador com usuário já existente.
  - **Método**: `PUT`
  - **Endpoint**: `/api/admins/{id_do_admin}`
  - **Payload**: `{ "usuario": "usuario_existente_de_outro_admin" }`
  - **Resultado Esperado**: Status 409 Conflict.

### 1.6. Alterar Senha do Administrador
- **Cenário**: Alterar senha com credenciais atuais corretas.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins/{id_do_admin}/change-password`
  - **Payload**: `{ "senhaAtual": "senha_antiga", "novaSenha": "novaSenhaSegura" }`
  - **Resultado Esperado**: Status 200 OK.
- **Cenário**: Tentar alterar senha com senha atual incorreta.
  - **Método**: `POST`
  - **Endpoint**: `/api/admins/{id_do_admin}/change-password`
  - **Payload**: `{ "senhaAtual": "senha_incorreta", "novaSenha": "novaSenhaSegura" }`
  - **Resultado Esperado**: Status 400 Bad Request.

### 1.7. Remover Administrador
- **Cenário**: Remover administrador existente (não sendo o último).
  - **Método**: `DELETE`
  - **Endpoint**: `/api/admins/{id_do_admin}`
  - **Resultado Esperado**: Status 200 OK.
- **Cenário**: Tentar remover o último administrador.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/admins/{id_do_ultimo_admin}`
  - **Resultado Esperado**: Status 409 Conflict.

## 2. Cenários de Teste para Crianças (`/api/criancas`)

### 2.1. Listar Crianças
- **Cenário**: Listar todas as crianças.
  - **Método**: `GET`
  - **Endpoint**: `/api/criancas`
  - **Resultado Esperado**: Status 200 OK, lista de crianças.
- **Cenário**: Listar crianças por `responsavelId`.
  - **Método**: `GET`
  - **Endpoint**: `/api/criancas?responsavelId={id_do_responsavel}`
  - **Resultado Esperado**: Status 200 OK, lista de crianças vinculadas ao responsável.

### 2.2. Criar Criança
- **Cenário**: Criar nova criança com dados válidos e responsável existente.
  - **Método**: `POST`
  - **Endpoint**: `/api/criancas`
  - **Payload**: `{ "nome": "Nova Criança", "dataNascimento": "2020-01-01", "responsavelId": {id_do_responsavel} }`
  - **Resultado Esperado**: Status 201 Created.

### 2.3. Atualizar Criança
- **Cenário**: Atualizar dados de uma criança existente.
  - **Método**: `PUT`
  - **Endpoint**: `/api/criancas/{id_da_crianca}`
  - **Payload**: `{ "nome": "Criança Atualizada", "turmaId": {id_da_turma} }`
  - **Resultado Esperado**: Status 200 OK.

### 2.4. Remover Criança
- **Cenário**: Remover criança existente.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/criancas/{id_da_crianca}`
  - **Resultado Esperado**: Status 200 OK.

## 3. Cenários de Teste para Responsáveis (`/api/responsaveis`)

### 3.1. Listar Responsáveis
- **Cenário**: Listar todos os responsáveis.
  - **Método**: `GET`
  - **Endpoint**: `/api/responsaveis`
  - **Resultado Esperado**: Status 200 OK, lista de responsáveis.

### 3.2. Criar Responsável
- **Cenário**: Criar novo responsável com dados válidos.
  - **Método**: `POST`
  - **Endpoint**: `/api/responsaveis`
  - **Payload**: `{ "nome": "Novo Responsável", "email": "novo.responsavel@example.com", "senha": "senhaSegura123" }`
  - **Resultado Esperado**: Status 201 Created.

### 3.3. Autenticar Responsável
- **Cenário**: Autenticar com credenciais válidas.
  - **Método**: `POST`
  - **Endpoint**: `/api/responsaveis/authenticate`
  - **Payload**: `{ "email": "email_existente@example.com", "senha": "senha_valida" }`
  - **Resultado Esperado**: Status 200 OK, token JWT e dados do responsável.

### 3.4. Remover Responsável
- **Cenário**: Remover responsável sem crianças vinculadas.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/responsaveis/{id_do_responsavel}`
  - **Resultado Esperado**: Status 200 OK.
- **Cenário**: Tentar remover responsável com crianças vinculadas.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/responsaveis/{id_do_responsavel_com_criancas}`
  - **Resultado Esperado**: Status 409 Conflict.

## 4. Cenários de Teste para Turmas (`/api/turmas`)

### 4.1. Listar Turmas
- **Cenário**: Listar todas as turmas.
  - **Método**: `GET`
  - **Endpoint**: `/api/turmas`
  - **Resultado Esperado**: Status 200 OK, lista de turmas.

### 4.2. Criar Turma
- **Cenário**: Criar nova turma com nome válido.
  - **Método**: `POST`
  - **Endpoint**: `/api/turmas`
  - **Payload**: `{ "nome": "Turma A" }`
  - **Resultado Esperado**: Status 201 Created.

### 4.3. Adicionar Crianças à Turma
- **Cenário**: Adicionar uma ou mais crianças a uma turma existente.
  - **Método**: `POST`
  - **Endpoint**: `/api/turmas/{id_da_turma}/add-criancas`
  - **Payload**: `{ "criancaIds": [{id_crianca_1}, {id_crianca_2}] }`
  - **Resultado Esperado**: Status 200 OK.

### 4.4. Remover Crianças da Turma
- **Cenário**: Remover uma ou mais crianças de uma turma.
  - **Método**: `POST`
  - **Endpoint**: `/api/turmas/{id_da_turma}/remove-criancas`
  - **Payload**: `{ "criancaIds": [{id_crianca_a_remover}] }`
  - **Resultado Esperado**: Status 200 OK.

### 4.5. Remover Turma
- **Cenário**: Remover turma vazia.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/turmas/{id_da_turma_vazia}`
  - **Resultado Esperado**: Status 200 OK.
- **Cenário**: Tentar remover turma com crianças vinculadas sem forçar.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/turmas/{id_da_turma_com_criancas}`
  - **Resultado Esperado**: Status 409 Conflict.
- **Cenário**: Remover turma com crianças vinculadas forçando a desvinculação.
  - **Método**: `DELETE`
  - **Endpoint**: `/api/turmas/{id_da_turma_com_criancas}?force=true`
  - **Resultado Esperado**: Status 200 OK, com indicação de crianças desvinculadas.

## 5. Considerações Gerais para Testes

- **Testes de Autorização**: Para endpoints que exigem autenticação, verificar se o acesso é negado sem um token JWT válido ou com um token inválido/expirado.
- **Validação de Entrada**: Testar todos os campos de entrada com valores inválidos (tipos errados, formatos incorretos, valores fora do range, campos obrigatórios ausentes) para garantir que a API retorne erros 400 Bad Request com mensagens claras.
- **Tratamento de Erros**: Verificar como a API se comporta em situações de erro interno (ex: falha na conexão com o banco de dados), esperando um status 500 Internal Server Error.
- **Performance**: Para cenários de listagem, considerar testes de performance com um grande volume de dados.
- **Segurança**: Além da autenticação, considerar testes de injeção SQL, XSS (se aplicável a inputs que são refletidos), e outras vulnerabilidades comuns de API.

