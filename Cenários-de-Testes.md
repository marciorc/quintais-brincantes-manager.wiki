## Cenários de Testes para AdminJS

Esta seção descreve cenários de testes que podem ser executados no painel administrativo do AdminJS para garantir a funcionalidade e integridade do sistema.

### 1. Testes de Autenticação e Acesso

*   **Cenário:** Login bem-sucedido com credenciais de superusuário.
    *   **Passos:**
        1.  Acessar `http://localhost:3001/admin`.
        2.  Inserir `superuser` no campo de usuário.
        3.  Inserir a `SUPERUSER_PASSWORD` configurada no `.env` no campo de senha.
        4.  Clicar em "Login".
    *   **Resultado Esperado:** Redirecionamento para o dashboard do AdminJS.

*   **Cenário:** Tentativa de login com credenciais inválidas.
    *   **Passos:**
        1.  Acessar `http://localhost:3001/admin`.
        2.  Inserir `superuser` e uma senha incorreta.
        3.  Clicar em "Login".
    *   **Resultado Esperado:** Mensagem de erro indicando credenciais inválidas e permanência na página de login.

### 2. Testes de Gestão de Crianças (CRUD)

*   **Cenário:** Criação de uma nova criança.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Crianças".
        3.  Clicar em "Nova Criança".
        4.  Preencher todos os campos obrigatórios (nome, data de nascimento, etc.).
        5.  Clicar em "Salvar".
    *   **Resultado Esperado:** A criança é adicionada à lista, e uma mensagem de sucesso é exibida.

*   **Cenário:** Edição de informações de uma criança existente.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Crianças".
        3.  Selecionar uma criança existente na lista.
        4.  Clicar em "Editar".
        5.  Modificar um ou mais campos.
        6.  Clicar em "Salvar".
    *   **Resultado Esperado:** As informações da criança são atualizadas, e uma mensagem de sucesso é exibida.

*   **Cenário:** Exclusão de uma criança.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Crianças".
        3.  Selecionar uma criança na lista.
        4.  Clicar em "Excluir".
        5.  Confirmar a exclusão.
    *   **Resultado Esperado:** A criança é removida da lista, e uma mensagem de sucesso é exibida.

### 3. Testes de Gestão de Responsáveis (CRUD)

*   **Cenário:** Criação de um novo responsável.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Responsáveis".
        3.  Clicar em "Novo Responsável".
        4.  Preencher todos os campos obrigatórios (nome, email, senha, etc.).
        5.  Clicar em "Salvar".
    *   **Resultado Esperado:** O responsável é adicionado à lista, e uma mensagem de sucesso é exibida.

*   **Cenário:** Edição de informações de um responsável existente.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Responsáveis".
        3.  Selecionar um responsável existente na lista.
        4.  Clicar em "Editar".
        5.  Modificar um ou mais campos.
        6.  Clicar em "Salvar".
    *   **Resultado Esperado:** As informações do responsável são atualizadas, e uma mensagem de sucesso é exibida.

*   **Cenário:** Exclusão de um responsável.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Responsáveis".
        3.  Selecionar um responsável na lista.
        4.  Clicar em "Excluir".
        5.  Confirmar a exclusão.
    *   **Resultado Esperado:** O responsável é removido da lista, e uma mensagem de sucesso é exibida.

### 4. Testes de Gestão de Turmas (CRUD)

*   **Cenário:** Criação de uma nova turma.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Turmas".
        3.  Clicar em "Nova Turma".
        4.  Preencher todos os campos obrigatórios (nome da turma, capacidade, etc.).
        5.  Clicar em "Salvar".
    *   **Resultado Esperado:** A turma é adicionada à lista, e uma mensagem de sucesso é exibida.

*   **Cenário:** Edição de informações de uma turma existente.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Turmas".
        3.  Selecionar uma turma existente na lista.
        4.  Clicar em "Editar".
        5.  Modificar um ou mais campos.
        6.  Clicar em "Salvar".
    *   **Resultado Esperado:** As informações da turma são atualizadas, e uma mensagem de sucesso é exibida.

*   **Cenário:** Exclusão de uma turma.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Turmas".
        3.  Selecionar uma turma na lista.
        4.  Clicar em "Excluir".
        5.  Confirmar a exclusão.
    *   **Resultado Esperado:** A turma é removida da lista, e uma mensagem de sucesso é exibida.

### 5. Testes de Gestão de Admins (CRUD)

*   **Cenário:** Criação de um novo administrador.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Admins".
        3.  Clicar em "Novo Admin".
        4.  Preencher todos os campos obrigatórios (nome, email, senha, etc.).
        5.  Clicar em "Salvar".
    *   **Resultado Esperado:** O administrador é adicionado à lista, e uma mensagem de sucesso é exibida.

*   **Cenário:** Edição de informações de um administrador existente.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Admins".
        3.  Selecionar um administrador existente na lista.
        4.  Clicar em "Editar".
        5.  Modificar um ou mais campos.
        6.  Clicar em "Salvar".
    *   **Resultado Esperado:** As informações do administrador são atualizadas, e uma mensagem de sucesso é exibida.

*   **Cenário:** Exclusão de um administrador.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Navegar para a seção "Admins".
        3.  Selecionar um administrador na lista.
        4.  Clicar em "Excluir".
        5.  Confirmar a exclusão.
    *   **Resultado Esperado:** O administrador é removido da lista, e uma mensagem de sucesso é exibida.

### 6. Testes do Dashboard Customizado

*   **Cenário:** Verificação dos links rápidos no dashboard.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Acessar o dashboard.
        3.  Clicar em cada um dos links rápidos (e.g., "Gerenciar Crianças", "Gerenciar Responsáveis").
    *   **Resultado Esperado:** Cada link redireciona corretamente para a seção correspondente no AdminJS.

### 7. Testes de Responsividade

*   **Cenário:** Verificação da interface em diferentes tamanhos de tela.
    *   **Passos:**
        1.  Fazer login no AdminJS.
        2.  Redimensionar a janela do navegador para simular diferentes dispositivos (desktop, tablet, mobile).
        3.  Navegar por diferentes seções do painel.
    *   **Resultado Esperado:** A interface se adapta corretamente aos diferentes tamanhos de tela, mantendo a usabilidade e o layout.