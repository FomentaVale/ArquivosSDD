# **Documento de Requisitos — Fornecedores e Produtos**

Este documento apresenta a especificação funcional e a modelagem de dados baseada no relacionamento **Um-para-Muitos (1:N)**. Um fornecedor pode ter múltiplos produtos vinculados, mas cada produto pertence obrigatoriamente a um único fornecedor responsável.

Abaixo está estruturado o **Documento de Requisitos** dividido entre Regras de Negócio, Requisitos Funcionais, Requisitos Não Funcionais e Modelo de Dados Relacional.

## 1. Regras de Negócio (RN)

As regras de negócio definem as premissas e restrições lógicas do sistema antes mesmo de pensarmos nas telas.

| ID | Regra | Descrição |
| :---- | :---- | :---- |
| **RN01** | Vínculo Obrigatório 1:N | Todo produto cadastrado deve estar obrigatoriamente vinculado a um fornecedor ativo existente no sistema (`fornecedor_id NOT NULL`). |
| **RN02** | Atributos de Aquisição | O preço de custo (R\$) e o prazo de entrega (em dias) são atributos diretos e obrigatórios do produto no momento do seu cadastro. |
| **RN03** | Unicidade de Dados | O CNPJ e o e-mail comercial do fornecedor, bem como o SKU do produto, devem ser únicos e exclusivos em toda a base de dados. |
| **RN04** | Integridade Referencial na Exclusão | Não é permitido excluir um fornecedor que possua produtos vinculados no sistema (`ON DELETE RESTRICT`). O operador deve desvincular/excluir os produtos antes de remover o fornecedor, recebendo HTTP 409 Conflict em caso de tentativa. |
| **RN05** | Controle de Acesso | Nenhuma operação de inclusão, alteração ou exclusão de dados pode ser realizada sem que o operador esteja autenticado via Bearer Token (Laravel Sanctum). |

## 2. Requisitos Funcionais (RF)

Os requisitos funcionais descrevem **o que** o sistema deve fazer (as ações que o usuário poderá executar).

| ID | Nome | Descrição | Prioridade |
| :---- | :---- | :---- | :---- |
| **RF01** | Cadastrar e Listar Fornecedores | O sistema deve permitir o cadastro de fornecedores com validação de CNPJ e e-mail únicos, bem como listar todos os fornecedores ativos (`status_ativo = true`) com a contagem de produtos associados (`produtos_count`). | Alta |
| **RF02** | Cadastrar e Listar Produtos | O sistema deve permitir o cadastro de produtos exigindo Nome, SKU único, Preço de Custo, Prazo de Entrega e a seleção obrigatória do Fornecedor por meio de um campo seletor (dropdown), sendo a Descrição opcional (`nullable`). A listagem deve exibir o nome do fornecedor responsável ao lado de cada produto. | Alta |
| **RF03** | Consulta de Produtos por Fornecedor (Master-Detail) | O sistema deve disponibilizar uma visualização filtrada onde, ao selecionar um fornecedor, são exibidos todos os produtos fornecidos por aquela empresa. | Alta |
| **RF04** | Gestão de Registros (Edição e Exclusão) | O sistema deve permitir editar os dados de fornecedores e produtos (`PUT/PATCH`), e permitir exclusões (`DELETE`) respeitando o bloqueio por integridade referencial (`RN04`). | Alta |
| **RF05** | Autenticação de Operador | O sistema deve fornecer uma tela inicial de login (e-mail e senha) autenticando via `POST /api/auth/login` e encerrando sessão via `POST /api/auth/logout`. O acesso aos módulos só deve ser liberado mediante validação com sucesso das credenciais. | Alta |

## 3. Requisitos Não Funcionais (RNF)

Os requisitos não funcionais descrevem **como** o sistema deve se comportar (qualidade, segurança, desempenho).

| ID | Categoria | Descrição |
| :---- | :---- | :---- |
| **RNF01** | Usabilidade e Interface | Interface SPA limpa, responsiva e intuitiva em React 18 + Tailwind CSS, com formulários orientativos e mensagens claras de validação e erro. |
| **RNF02** | Performance | Respostas da API e transições de tela em menos de 1 segundo para operações locais. |
| **RNF03** | Confiabilidade e Integridade | Operações de banco executadas sob transações ACID no MySQL/InnoDB para garantir consistência entre chaves primárias e estrangeiras. |
| **RNF04** | Banco de Dados XAMPP | O sistema deve utilizar exclusivamente o banco relacional MySQL 8.0 / MariaDB disponibilizado via XAMPP (Porta 3306, banco `gestao_fornecedores`) com phpMyAdmin habilitado para gestão visual, garantindo persistência entre reinicializações e integridade referencial nativa. |
| **RNF05** | Padrão de API REST | Comunicação stateless entre frontend e backend padronizada em JSON via HTTP com códigos de status canônicos (200, 201, 204, 401, 403, 404, 409, 422). |

## 4. Modelo de Dados Relacional (1:N)

Para refletir o controle de acesso (`RN05`) e o relacionamento **Um-para-Muitos (1:N)** (`RN01`), a estrutura do banco de dados `gestao_fornecedores` no MySQL/XAMPP opera com **três tabelas**: `usuarios`, `fornecedores` e `produtos`, armazenando a chave estrangeira `fornecedor_id` diretamente na tabela `produtos`.

### 1. Tabela `usuarios`

Armazena os operadores autorizados a autenticar na API (`RN05`, `RF05`).

* **id** (`BIGINT UNSIGNED`, **Chave Primária - PK**, `AUTO_INCREMENT`): Identificador único do operador.
* **nome** (`VARCHAR(150)`): Nome completo do operador.
* **email** (`VARCHAR(255)`, **UNIQUE**): E-mail de login do operador.
* **senha** (`VARCHAR(255)`): Hash Bcrypt da senha.
* **created_at / updated_at** (`TIMESTAMP`): Datas automáticas de criação e atualização.

### 2. Tabela `fornecedores`

Guarda os dados que pertencem exclusivamente ao fornecedor.

* **id** (`BIGINT UNSIGNED`, **Chave Primária - PK**, `AUTO_INCREMENT`): Identificador único do fornecedor.
* **razao_social** (`VARCHAR(255)`): Nome empresarial do fornecedor.
* **cnpj** (`VARCHAR(18)`, **UNIQUE**): Documento único (`RN03`).
* **email** (`VARCHAR(255)`, **UNIQUE**): E-mail comercial único do fornecedor (`RN03`).
* **telefone** (`VARCHAR(20)`, `NULLABLE`): Telefone de contato principal (opcional).
* **status_ativo** (`BOOLEAN`, `DEFAULT TRUE`): Indica se o fornecedor está ativo para receber vínculos de produtos (`RN01`).
* **created_at / updated_at** (`TIMESTAMP`): Datas automáticas de criação e atualização.

### 3. Tabela `produtos`

Guarda os dados inerentes ao produto e sua referência direta ao fornecedor responsável (`1:N`).

* **id** (`BIGINT UNSIGNED`, **Chave Primária - PK**, `AUTO_INCREMENT`): Identificador único do produto.
* **nome** (`VARCHAR(255)`): Nome comercial do produto.
* **sku** (`VARCHAR(50)`, **UNIQUE**): Código interno/SKU único do produto (`RN03`).
* **descricao** (`TEXT`, `NULLABLE`): Detalhes e especificações opcionais do produto.
* **preco_custo** (`DECIMAL(10,2)`): Valor de aquisição do produto (`RN02`).
* **prazo_entrega_dias** (`INT`): Prazo estimado de entrega fornecido pelo fabricante (`RN02`).
* **fornecedor_id** (`BIGINT UNSIGNED`, **Chave Estrangeira - FK**, `NOT NULL`, `ON DELETE RESTRICT`): Referência obrigatória ao `id` do fornecedor responsável (`RN01`, `RN04`).
* **created_at / updated_at** (`TIMESTAMP`): Datas automáticas de criação e atualização.

Pesquisado e desenvolvido por Gabriel Ferreira da Silva
