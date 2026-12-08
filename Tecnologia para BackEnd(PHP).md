# **Tecnologia para BackEnd (PHP 8.3 / Laravel 11.x)**

## Condições de Conclusão

Para adaptar o **Spec-Driven Development (SDD)** especificamente ao ecossistema **PHP 8.3 com Laravel 11.x (MVC)**, este documento define a arquitetura padrão da API RESTful stateless e o mapeamento relacional **1:N (Um-para-Muitos)** no Eloquent ORM com persistência exclusiva em **MySQL 8.0 / MariaDB via XAMPP**.

No modelo relacional **1:N (Um-para-Muitos)**, cada fornecedor possui múltiplos produtos e cada produto pertence obrigatoriamente a um único fornecedor, com mapeamento realizado por meio dos métodos `hasMany()` e `belongsTo()` nos Models (`app/Models/`), mantendo os atributos de aquisição (`preco_custo` e `prazo_entrega_dias`) diretamente na tabela `produtos` (`RN01`, `RN02`).

Abaixo estão as especificações técnicas oficiais para o desenvolvimento em Laravel 11.x.

## 1. Stack e Dependências Principais (`composer.json`)

* **Laravel Controllers & Routing:** Controllers nativos em app/Http/Controllers/ registrados em routes/api.php ou routes/web.php.  
* **Eloquent ORM & Migrations:** Para mapeamento objeto-relacional (Models em app/Models/) e controle de versão de banco (Migrations em database/migrations/).  
* **Database (SQLite / MySQL):** SQLite (database/database.sqlite) para desenvolvimento rápido ou MySQL (XAMPP / Porta 3306).  
* **Recursos Nativos do PHP 8.3:** Constructor Property Promotion e strict\_types=1 para escrita limpa e segura sem boilerplate.  
* **Form Requests & API Resources:** Form Requests dedicados em app/Http/Requests/ para validação com rules() e API Resources em app/Http/Resources/ para transformação e padronização JSON.  
* **Laravel Sanctum / Breeze:** Para autenticação de APIs, tokens e controle de acesso seguro.

## 2. Configuração de Conexão (`.env`)

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=gestao_fornecedores
DB_USERNAME=root
DB_PASSWORD=
```

## 3. Mapeamento de Banco de Dados, Relacionamentos e Governança

No Eloquent ORM, o relacionamento **1:N** entre `Fornecedor` e `Produto` é mapeado via `hasMany(Produto::class, 'fornecedor_id')` em `Fornecedor` e `belongsTo(Fornecedor::class, 'fornecedor_id')` em `Produto`. Nas migrations do MySQL (engine InnoDB), a integridade referencial impõe a trava `restrictOnDelete()` (`ON DELETE RESTRICT`), garantindo o bloqueio de exclusão de fornecedores com produtos vinculados (`RN04`, HTTP 409 Conflict).

Os testes automatizados (`php artisan test`) utilizam a trait `RefreshDatabase` conectada ao banco MySQL/XAMPP, respeitando o princípio de TDD inegociável da Constituição.

A governança do projeto segue rigorosamente o Spec-Driven Development (SDD), com suporte às diretrizes de IA via Laravel Boost (`.ai/guidelines/*`) e a constituição técnica central do projeto mantida em `memory/constitution.md` (GitHub Spec Kit).

Pesquisado e desenvolvido por Gabriel Ferreira da Silva 