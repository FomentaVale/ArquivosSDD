# **Especificação de Telas do Front-End — UX/UI e Fluxos Visuais (SPA React 18)**

**Módulos Visuais, Estados de Interface, Modais e Interação 1:N integrados à API RESTful Stateless (PHP 8.2+ / Laravel 12.x + MySQL via XAMPP)**

---

## 1. Visão Geral de UX/UI e Navegação da SPA

A interface do sistema de **Gestão de Fornecedores e Produtos** é construída como uma **Single Page Application (SPA)** em **React 18 + Vite + TypeScript 5 + Tailwind CSS**, estruturada em **4 módulos visuais principais** com layout responsivo e proteção de rotas via `ProtectedRoute` (`AuthContext` + Bearer Token armazenado em `localStorage` sob a chave `'@app:token'`).

* **Layout Compartilhado (Rotas Protegidas):** Barra de navegação superior responsiva com links para **Fornecedores** (`/fornecedores`), **Produtos** (`/produtos`), identificação do operador autenticado e botão **Sair** (`POST /api/auth/logout`, removendo `'@app:token'` e redirecionando para `/login`).
* **Desacoplamento Stateless:** Todas as telas consomem a API RESTful do Laravel 12.x (`http://localhost:8000/api`) via Axios com header `Authorization: Bearer <token>`, sem dependência de Blade, sessão ou cookies CSRF.
* **Feedback Visual Padronizado:** Todas as telas implementam estados explícitos de **Carregamento (Skeleton/Spinner)**, **Estado Vazio (Empty State)**, **Sucesso (Toast)**, **Validação Inline (HTTP 422)** e **Conflito/Erro (Modal/Alert)**.

---

## 2. Especificação das 4 Telas da SPA

### Tela 1 — Login de Operador (`/login` · `LoginPage.tsx`)

* **Objetivo:** Autenticar o operador para liberar acesso aos módulos protegidos (`RN05`, `RF05`).
* **Elementos de UI:**
  * Card centralizado com título do sistema e formulário contendo os campos **E-mail** (`type="email"`, obrigatório) e **Senha** (`type="password"`, obrigatório).
  * Botão **Entrar** com estado de loading (`disabled` + spinner durante a requisição).
* **Integração API:** `POST /api/auth/login` enviando `{ email, senha }`.
* **Comportamento e Estados:**
  * **Sucesso (`200 OK`):** Persiste `token` em `localStorage.setItem('@app:token', token)`, atualiza `AuthContext` e redireciona para `/fornecedores`.
  * **Credenciais Inválidas (`401 Unauthorized`):** Exibe alerta visual claro ("E-mail ou senha inválidos.") sem recarregar a página.
  * **Campos Inválidos (`422 Unprocessable Entity`):** Exibe mensagens de erro diretamente abaixo de cada campo.

---

### Tela 2 — Gestão de Fornecedores (`/fornecedores` · `FornecedoresPage.tsx`)

* **Objetivo:** Listar, filtrar, cadastrar, editar e excluir fornecedores, exibindo a contagem de produtos vinculados (`RF01`, `RF04`, `RN03`, `RN04`).
* **Elementos de UI:**
  * Cabeçalho com campo de busca (`?termo=...`) e botão **Novo Fornecedor**.
  * Tabela paginada exibindo: **Razão Social**, **CNPJ**, **E-mail**, **Telefone**, **Status** (`Ativo`/`Inativo`), **Qtd. Produtos** (`produtos_count`) e coluna de **Ações** (**Ver Produtos**, **Editar**, **Excluir**).
  * **Modal de Cadastro/Edição:** Campos `razao_social` (obrigatório), `cnpj` (com máscara e unicidade), `email` (obrigatório e único), `telefone` (opcional) e `status_ativo` (checkbox/toggle, padrão ativo).
  * **Modal de Confirmação de Exclusão:** Solicita confirmação antes de disparar `DELETE /api/fornecedores/{id}`.
  * **Modal de Alerta de Conflito (`RN04`):** Exibido automaticamente em caso de resposta `409 Conflict`, explicando que o fornecedor possui produtos vinculados e oferecendo atalho para abrir `/fornecedores/:id/produtos`.
* **Integração API:**
  * `GET /api/fornecedores?termo=...` (`200 OK`)
  * `POST /api/fornecedores` (`201 Created` / `422`)
  * `PUT /api/fornecedores/{id}` (`200 OK` / `404` / `422`)
  * `DELETE /api/fornecedores/{id}` (`204 No Content` / `404` / `409 Conflict`)

---

### Tela 3 — Gestão de Produtos (`/produtos` · `ProdutosPage.tsx`)

* **Objetivo:** Listar, filtrar, cadastrar, editar e excluir produtos com vínculo obrigatório 1:N a um fornecedor ativo (`RF02`, `RF04`, `RN01`, `RN02`, `RN03`).
* **Elementos de UI:**
  * Cabeçalho com campo de busca (`?termo=...`) e botão **Novo Produto**.
  * Tabela paginada exibindo: **Nome**, **SKU**, **Fornecedor Responsável** (`fornecedor.razao_social`), **Preço de Custo (R\$)**, **Prazo de Entrega (dias)** e **Ações** (**Editar**, **Excluir**).
  * **Modal de Cadastro/Edição:**
    * `nome` (obrigatório)
    * `sku` (obrigatório, único)
    * `descricao` (textarea opcional)
    * `preco_custo` (input numérico com máscara monetária R\$, > 0)
    * `prazo_entrega_dias` (input inteiro, > 0)
    * `fornecedor_id` (**Seletor Dropdown dinâmico obrigatório** populado com fornecedores ativos de `GET /api/fornecedores`, garantindo `RN01`).
* **Integração API:**
  * `GET /api/produtos?termo=...` (`200 OK`)
  * `POST /api/produtos` (`201 Created` / `422`)
  * `PUT /api/produtos/{id}` (`200 OK` / `404` / `422`)
  * `DELETE /api/produtos/{id}` (`204 No Content` / `404`)

---

### Tela 4 — Consulta Master-Detail (`/fornecedores/:id/produtos` · `MasterDetailFornecedorPage.tsx`)

* **Objetivo:** Apresentar o detalhamento completo de um fornecedor acompanhado da listagem de todos os produtos vinculados a ele na relação 1:N (`RF03`).
* **Elementos de UI:**
  * **Cabeçalho Master (Card do Fornecedor):** Exibe Razão Social, CNPJ, E-mail, Telefone, Status (`Ativo`/`Inativo`) e botão **Voltar para Fornecedores**.
  * **Seção Detail (Tabela de Produtos Vinculados):** Lista Nome, SKU, Descrição, Preço de Custo (R\$) e Prazo de Entrega (dias) dos produtos daquele fornecedor, com atalhos para editar/excluir produto.
  * **Estado Vazio:** Quando o fornecedor ainda não possui produtos vinculados, exibe mensagem orientativa com botão para cadastrar um produto.
  * **Estado 404:** Se o `:id` informado na URL não existir, exibe aviso amigável com botão de retorno para `/fornecedores`.
* **Integração API:** `GET /api/fornecedores/{id}/produtos` (`200 OK` / `404 Not Found`).

---

## 3. Matriz de Tratamento Visual de Respostas HTTP

Todas as 4 telas respeitam o mapeamento canônico de códigos HTTP definidos na Constituição:

| Código HTTP | Significado na API Laravel 12.x | Comportamento Visual na SPA (React 18) |
| :---: | :--- | :--- |
| **`200 OK`** | Consulta ou atualização executada com sucesso. | Atualiza estado local, fecha modal (se edição) e exibe Toast de confirmação. |
| **`201 Created`** | Novo fornecedor ou produto persistido no MySQL. | Exibe Toast de sucesso, fecha modal e recarrega a listagem. |
| **`204 No Content`** | Exclusão ou logout concluído sem corpo de resposta. | Remove item da listagem com Toast de sucesso (ou limpa token e redireciona no logout). |
| **`401 Unauthorized`** | Token ausente, inválido ou expirado; credenciais incorretas no login. | Limpa `'@app:token'` do `localStorage` e redireciona para `/login` (ou exibe erro no formulário de login). |
| **`403 Forbidden`** | Operação não permitida para o operador autenticado. | Exibe alerta visual informando falta de permissão. |
| **`404 Not Found`** | Recurso (fornecedor ou produto) não encontrado. | Exibe tela/alerta de registro não encontrado com botão para voltar à listagem. |
| **`409 Conflict`** | Tentativa de excluir fornecedor com produtos vinculados (`RN04`). | Abre Modal de Alerta de Conflito exibindo a mensagem da API e atalho para a tela Master-Detail. |
| **`422 Unprocessable Entity`** | Erro de validação em Form Request (CNPJ/e-mail/SKU duplicado, campo obrigatório ausente, valor inválido). | Mapeia `errors` sob cada input com borda vermelha e mensagem específica. |
| **`500 Internal Server Error`** | Falha inesperada no servidor Laravel/MySQL. | Exibe alerta global amigável permitindo tentar novamente. |

---

## 4. Matriz de Rastreabilidade (Telas ➔ API ➔ Requisitos)

| Requisito / Regra | Rota SPA | Componente React | Endpoint API (Laravel 12.x) | Regra / Estado Garantido |
| :--- | :--- | :--- | :--- | :--- |
| **`RF05` / `RN05`** | `/login` | `LoginPage.tsx` | `POST /api/auth/login`, `POST /api/auth/logout` | Autenticação stateless via Bearer Token (`'@app:token'`). |
| **`RF01` / `RN03`** | `/fornecedores` | `FornecedoresPage.tsx` | `GET / POST / PUT /api/fornecedores` | CRUD de fornecedores com CNPJ/e-mail únicos e `produtos_count`. |
| **`RF04` / `RN04`** | `/fornecedores` | `FornecedoresPage.tsx` | `DELETE /api/fornecedores/{id}` | Bloqueio de exclusão com produtos vinculados (Modal HTTP `409`). |
| **`RF02` / `RN01` / `RN02` / `RF04`** | `/produtos` | `ProdutosPage.tsx` | `GET / POST / PUT / DELETE /api/produtos` | CRUD de produtos 1:N com dropdown obrigatório de fornecedor ativo e preço/prazo diretos. |
| **`RF03`** | `/fornecedores/:id/produtos` | `MasterDetailFornecedorPage.tsx` | `GET /api/fornecedores/{id}/produtos` | Visão Master-Detail com tratamento de estado vazio e `404`. |

---

## 5. Execução Local do Ambiente (SPA + API + XAMPP)

1. Iniciar **Apache** (porta `80`, phpMyAdmin em `http://localhost/phpmyadmin`) e **MySQL** (porta `3306`, banco `gestao_fornecedores`) no **XAMPP Control Panel**.
2. No backend Laravel: `composer install`, `php artisan migrate --seed` e `php artisan serve` (porta `8000`).
3. No frontend React: `npm install` e `npm run dev` (porta `5173`).

Pesquisado e desenvolvido por Gabriel Ferreira da Silva
